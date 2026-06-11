# 15. Sharding Without Tears

> **The question.** Your primary database is a beautiful machine with 96 cores and 768 GB of RAM, and it is at 85% of everything. The next box up costs 4× for 1.5× capacity — and after that there is no next box. You must split the data across machines. Decide *how to split*, *who routes*, and — the part everyone underestimates — *how to re-split later without downtime*.

## Before sharding: exhaust the cheaper exits

Sharding is irreversible complexity: cross-shard queries, cross-shard transactions (Chapter 19), fan-out reads, harder backups, harder migrations — forever. So first: read replicas for read scale (Chapter 18), caching (Chapters 8–9), write batching (Chapter 14), archiving cold data, and **vertical partitioning** — moving whole tables to their own databases (`orders` here, `analytics_events` there). Vertical partitioning splits by *function* and often buys years; its ceiling is the single biggest table. When *one table's* write volume or size exceeds one machine — that's the genuine sharding moment: **horizontal partitioning**, splitting a table's *rows* across machines by a **shard key**.

## Choosing the split: three strategies, three failure modes

**Range** — rows partitioned by key intervals (`user_id` 1–10M → shard A…). Range scans on the key stay efficient and locality is great. The trap: *correlated load*. Shard by time (or auto-increment ID) and **all** writes land on the newest shard — one machine does today's work while yesterday's machines retire. Range-sharding by time is the classic self-own; range works when access is uniform across the keyspace.

**Hash** — `shard = hash(key) mod N` (mod N for now; Chapter 17 fixes what mod breaks). Load spreads statistically evenly — the default choice. The price: adjacent keys scatter, so range queries on the shard key become scatter-gather across every shard.

**Directory** — a lookup service maps each key (or key-bucket) to its shard explicitly. Maximum control — migrate any single tenant anywhere, place big customers on dedicated hardware — at the cost of running one more critical, cached, highly-available component that every request consults.

The deeper decision is the **shard key itself**, and it's a product decision wearing a database costume: the key determines which queries stay single-shard (fast, transactional) and which become scatter-gather (slow, eventually-consistent). Shard a chat app by `user_id` and a conversation between two users spans two shards; shard by `conversation_id` and "list my conversations" fans out. **Pick the key that keeps your highest-value query single-shard**, and accept the fan-out on the rest — or maintain a second, differently-keyed copy of the data for the second query (an index you keep at the system level, paying Chapter 7's write tax at datacenter scale).

## The trick that saves you later: logical shards

Never create exactly as many shards as you have machines. Create **many logical shards** (say 64) and map them onto few physical servers (say 4, hosting 16 each — separate schemas/databases on one instance). Routing becomes two layers:

```
key → hash(key) mod 64 → logical shard L  → (lookup table) → physical server P
```

Scaling from 4 to 8 servers now means **moving whole logical shards** — copy `insta_37`'s data to the new box, flip one row in the mapping table — instead of re-hashing every row of everything. Resharding becomes file copying plus a config change. Every mature sharded system (and every "managed" one, under the hood) does this; the number of teams that learn it *after* their first migration is the reason this chapter exists. Operational corollary: schema changes now run 64 times — automate migrations on day one.

## Who routes?

- **App-side** (a library resolves the shard per query): no extra hop; but routing logic is welded into every service and language, and config changes must deploy everywhere.
- **Proxy** (a stateless router speaks the DB wire protocol, inspects the key, forwards): one place for routing/failover logic, invisible to apps; one more hop and one more fleet to operate.
- **Coordinator-in-database** (Vitess/Citus-style): the database *system* owns sharding; closest to having your cake, at the cost of adopting heavyweight infrastructure.

All three are fine. What's not fine is *implicit* routing — three services each with a slightly different `hash(key)`. One team, one function, one source of truth for the map.

## Resharding live — the migration playbook

The migration that "can wait" arrives on its own schedule (a shard at 90% disk). Moving shard L from server A to B with zero downtime is a dance you should know cold:

1. **Bulk copy** L's data A→B while A keeps serving (snapshot + ongoing replication of new changes — CDC or native replication).
2. **Catch up** until B trails A by near-zero.
3. **Dual-write window** (optional, paranoia-grade): writes go to both; reads still from A; compare.
4. **Cutover:** briefly pause writes to L (sub-second, queue them at the router), wait for B to drain the last replicated events, flip the mapping L→B, release writes.
5. **Verify, then retire** A's copy after a read-only grace period (checksum row counts and samples — *then* delete).

Every step is boring; the choreography is the product. Practice it before you need it.

## Hot shards — when math meets celebrity

Hashing spreads *keys* evenly, not *load*: one viral celebrity, one flash-sale SKU, one whale tenant, and their shard glows red while siblings idle. Eskalation ladder:

1. **Cache** the hot entity in front (Chapters 8–9) — hot *reads* usually die here.
2. **Split** the hot logical shard (one reason to over-provision logical shards from day one).
3. **Salt** the hot key: write `celebrity#0…celebrity#15` across 16 shards, aggregate on read — Chapter 14's partition-the-counter trick, generalized. (Cost: reads fan out 16-ways; only do this for the handful of keys that earn it.)
4. **Isolate**: directory-route the whale to dedicated hardware.

> **Analogy.** A city library splitting into branches. Split by author A–F, G–M… (range) and the fiction-heavy branch drowns. Split by membership-card hash and load evens out — but "show me everything by one author" now means phoning every branch (scatter-gather). And whichever way you split, the branch holding the new bestseller queues out the door (hot shard) — no partitioning scheme repeals popularity; you handle stars specially (more copies = caching/salting).

## What you gave up — say it out loud

- **Cross-shard transactions:** sequence-of-single-shard-operations + compensation (sagas), or Chapter 19's 2PC with its costs. Design invariants to live inside one shard whenever possible.
- **Cross-shard queries:** scatter-gather with partial-failure semantics, or a replicated read model (CDC into a warehouse/search index) for analytics.
- **Global uniqueness:** auto-increment is dead; Chapter 16 rebuilds IDs.
- **Operational surface:** N of everything. Invest in fleet automation before N grows teeth.

## Build it yourself

1. Build a toy: 8 logical shards (8 schemas) on 2 local MySQL/Postgres instances, an app-side router with a `logical→physical` map, and a `users` table sharded by `hash(user_id)`. Run an ALTER across all 8 — feel why migration tooling is day-one work.
2. Add a third instance and live-migrate two logical shards onto it using the 5-step playbook (use replication or a copy script + change-log table). Measure write-pause duration at cutover. Target: < 1 s.
3. Make one key receive 100× traffic (Zipf load generator). Watch one shard saturate; fix it with key-salting; measure read-side cost of aggregation.
4. Implement one scatter-gather query ("top 10 newest users overall") with a per-shard timeout and a partial-results policy. Decide — and document — what happens when one shard times out. That decision *is* distributed systems.

---

*Sharding killed the auto-increment column. Next: minting identifiers on a thousand machines at once — without ever colliding and without queueing at a single counter.* [→ Chapter 16](16-unique-ids.md)
