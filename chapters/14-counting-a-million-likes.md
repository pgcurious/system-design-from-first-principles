# 14. Counting a Million Likes — Aggregation Under Write Pressure

> **The question.** Posts receive likes, views, and hashtag uses at 200,000 events/second across the site — but a viral post alone takes 30,000/second. Product wants counters that feel live ("1.2M views"). `UPDATE counts SET n = n + 1` at 30k/s on one row will not survive (Chapters 4–5 told you why: one hot row = one lock queue). Build the ladder from naive to industrial — and know what each rung silently gives up.

## Rung 0 — One UPDATE per event

Correct, transactional, simple — and physically bounded: a single row's increments serialize on its lock, each paying a WAL append (Chapter 11) and index work (Chapter 7). A few thousand per second per row on a good day. The deeper indictment: the database is doing 30,000 *durable, isolated transactions* per second to record information whose value is "approximately 1.2 million". **Precision is being purchased at a price the product never asked to pay.** That observation — match the guarantee to the need — funds every rung below.

## Rung 1 — Batch in memory, flush on a clock

Keep `ConcurrentHashMap<PostId, LongAdder>` in each API server; flush every T seconds: for each entry, one `UPDATE n = n + delta`, and reset. 30,000 events on one post in a window become **one** row write. Database write rate drops from events/sec to ~(hot keys × servers)/T.

Costs, named honestly:

- **Staleness ≤ T.** Counters lag up to T seconds. For "views", nobody can tell; for "items remaining in flash sale", they can (that one isn't a counter — it's inventory; Chapter 5 owns it).
- **Crash loses a window.** A server dying loses its unflushed deltas — *forever*, because acknowledged events lived only in RAM. For views: shrug. For billing events: criminal. (Rung 3 fixes this.)
- **Flush correctness bug-magnet:** read-the-map-then-reset must not lose increments racing the flush.

That third point deserves its own rung, because the naive fix is instructive failure:

## Rung 2 — The two-maps swap

Lock the whole map during flush ("stop the world"): correct, but every request thread stalls for the flush duration — milliseconds of global pause every T seconds, p99 ruined. Deep-copying the map then resetting isn't atomic either (increments between copy and reset vanish).

The clean pattern is **double buffering** — keep two maps, `active` and `draining`, and make the *swap* the only synchronized instant:

```java
AtomicReference<ConcurrentHashMap<K, LongAdder>> active = new AtomicReference<>(new ConcurrentHashMap<>());

void record(K key) {                       // hot path: lock-free
    active.get().computeIfAbsent(key, k -> new LongAdder()).increment();
}

void flush() {                             // every T seconds
    var draining = active.getAndSet(new ConcurrentHashMap<>());  // O(1) atomic swap
    // brief grace period for threads mid-increment on the old map
    drainToDatabase(draining);             // leisurely; nobody is waiting on this map
}
```

Writers never block; the flusher works on a map no writer holds. (The "brief grace period" is real engineering — either tolerate a microscopic late-increment window, or close it with striped locks / epoch counters. Know it exists.) The same double-buffer move appears in metrics libraries, GC algorithms, and graphics pipelines: **swap pointers, not data.**

> **Analogy.** A temple donation box. Counting every coin the moment it drops would need a clerk per devotee, all fighting over one ledger. Instead: coins drop freely all day (lock-free `active`); at each hour, swap in an empty box and count the full one at a desk in the back (`draining`). The displayed total runs an hour behind, and nobody believes the temple is poorer for it.

## Rung 3 — Make the events durable first: partition the stream

Rung 2 still loses crashed windows, still has N servers × flush all updating the same hot rows, and still can't replay history ("recount views excluding bots"). All three fall to one structural move: **append events to a partitioned log (Kafka-style) before counting** (the broker's own internals are Chapter 20).

```
producers → log, partitioned by hash(post_id)
             └→ consumer per partition: aggregate in memory, flush deltas on a clock
```

What partitioning buys, from first principles:

- **All events for a given post land in one partition**, consumed by exactly one consumer → that consumer is the **single writer** for those keys (Chapter 4, Rung 0: the cheapest synchronization is no sharing). No cross-server contention exists *anywhere*.
- **Durability moved up front:** the log fsyncs/replicates on ingest; a crashed consumer restarts from its last committed offset and recounts — windows are never lost, merely late.
- **Replayability:** the raw events outlive their aggregation. New metric? Re-run a consumer from offset 0.

The fine print: **at-least-once** delivery means a consumer that flushed but crashed before committing its offset will recount that window → overcounts. Either make flushes idempotent (store `(partition, window) → delta` keyed uniquely — re-flushing overwrites, not adds) or accept ~0.01% inflation in a vanity metric. Decide *in writing*; this is the kind of clause that surfaces in incident reviews. (For the keys so hot that even counting them strains a consumer — count *approximately*: Chapter 24's sketches.)

## Interlude — the herd you just created

Batching on a clock synchronizes behavior, and synchronized behavior is the root of the **thundering herd**: every server flushing at :00 exactly; every client whose connection dropped retrying at the same instant; every cache entry with TTL 300 expiring together and stampeding the database for the same recompute. Three reflexes, applicable everywhere:

1. **Jitter** every period and TTL (`T + rand(0, T/10)`) — desynchronize by design.
2. **Exponential backoff with jitter** on retries — a failing dependency must see *decreasing*, scattered pressure, not a synchronized drumbeat (retries without backoff are a self-inflicted DDoS that prevents the very recovery they're waiting for).
3. **Request coalescing** (singleflight): when 500 threads miss the same cache key, let *one* recompute while 499 wait for its result — the herd collapses to a single hoofprint.

## The ladder, summarized

| Rung | DB writes/sec | Loss window | Lag | Machinery |
|---|---|---|---|---|
| Per-event UPDATE | = events | none | none | none — and it dies |
| Clock batch | keys×servers/T | T (crash) | ≤T | map + flusher |
| Two-maps swap | same | T (crash) | ≤T | + lock-free hot path |
| Partitioned log | keys/T | none (replay) | ≤T+lag | broker, consumers, idempotent flush |

## Build it yourself

1. Benchmark rung 0 honestly: parallel clients incrementing one row vs 10k rows. Find your DB's hot-row ceiling.
2. Implement rungs 1→2; kill -9 under load and *measure* the lost-window size; prove the two-maps version never blocks the hot path (p99 across flushes).
3. Implement rung 3 on Kafka/Redpanda: partition by key, idempotent window flushes, then kill consumers mid-flush and verify totals are exact after recovery — that's the whole point of the rung.
4. Simulate a cache stampede (10k concurrent misses on one key) and fix it with singleflight + TTL jitter; plot database QPS before/after.

---

*One machine's counters are tamed. But the data itself is outgrowing any one machine. Time to cut it into pieces — carefully.* [→ Chapter 15](15-sharding.md)
