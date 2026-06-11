# 16. Unique IDs Without a Single Counter

> **The question.** Chapter 15 sharded your `posts` table across 16 servers. `AUTO_INCREMENT` now mints the same ID on every shard. You need IDs that are: globally unique, mintable on any machine without coordination, *roughly time-ordered*, and compact. Pick any three… or derive the design that gets you all four.

## Why "just use a random UUID" costs real money

UUIDv4 (122 random bits) nails uniqueness-without-coordination — collision odds are cosmic-ray territory. Two production costs, though, both rooted in earlier chapters:

1. **Random inserts into a sorted structure.** Your primary key lives in a B+ tree (Chapter 7), and clustered storage (InnoDB) keeps rows in PK order. Sequential-ish keys append neatly to the rightmost page — warm, in cache, minimal splits. Random keys land *anywhere*: cold pages dragged in, page splits everywhere, the working set becomes the whole index. Bulk-load benchmarks routinely show **2–6× slower** sustained ingestion with v4 UUID PKs vs sequential keys (you measured this yourself in Chapter 7's exercises, if you kept the receipts).
2. **16 bytes, multiplied.** The PK is carried inside *every secondary index entry* (Chapter 7's double-hop). 16 bytes vs 8, times rows, times indexes — RAM that stops fitting, cache hit rates that quietly sag.

So randomness is simultaneously the feature (no coordination) and the bug (no locality). The craft is keeping exactly enough randomness.

## The ladder of designs

**Central ticket server.** One tiny service (classically a one-row MySQL using `REPLACE INTO` against an auto-increment) hands out IDs. Strictly ordered, simple — and it's a single point of failure with a network round trip in every write path. The folk-fix: *two* ticket servers, one minting odd, one minting even (`auto_increment_increment=2`, offsets 1 and 2), clients alternating. HA achieved; strict ordering relaxed to "roughly". Verdict: fine at modest scale; a coordination bottleneck by construction (Chapter 4, Rung 1, wearing a service costume).

**Interval leasing.** Each app server leases a *block* from the central counter — "IDs 5,000,000–5,000,999 are yours" — and mints locally from its block, returning for more when exhausted. Coordination cost amortizes 1000×; a crashed server leaks its unused block (gaps — harmless); IDs are ordered only between lease boundaries. This is the connection-pool insight (Chapter 2) applied to a number line: *batch the expensive acquisition*.

**Snowflake-style: structured local minting.** Remove the central party entirely by making the ID a composition that's unique *by construction*:

```
64 bits = 1 sign | 41 timestamp (ms since custom epoch) | 10 worker id | 12 sequence
```

- **41 bits of milliseconds** ≈ 69 years from your epoch — and being the *top* bits, IDs sort by creation time. B+ trees get their warm right edge back.
- **10 bits of worker** = 1,024 minting machines, no two alike → cross-machine uniqueness with zero runtime coordination (the coordination moved *off the hot path* into worker-ID assignment: config, ZooKeeper lease, or k8s ordinal).
- **12 bits of sequence** = 4,096 IDs per millisecond per worker (4M/s/worker); on overflow, spin to the next millisecond.

One 64-bit integer: unique, locally minted, time-sorted, half the size of a UUID. The engineering residue is **clocks**: NTP stepping time *backwards* could re-mint a past millisecond → duplicates. Mandatory defenses: remember `last_timestamp` and refuse/wait when `now < last` (alarm if the gap is large); run NTP in slew mode (drift the clock, never jump it). The id-generator is the one service where "the clock moved back 30 s" is a sev-1 — Chapter 21 will trust clocks even less. A softer residue: IDs leak metadata (creation time, worker, throughput — Chapter 4 of every competitor-analysis playbook); encode them (base62) and never treat IDs as secrets (capability links are Chapter 9's job, with HMACs).

**Standardized middle ground:** **UUIDv7** — 48 bits of Unix-milliseconds up top, then version bits, then ~74 random bits. Time-ordered like Snowflake (B+ trees happy), standard like UUID (every language, every DB), no worker registry (randomness replaces it), still 16 bytes. New systems without extreme scale or 8-byte constraints should default here. **MongoDB's ObjectId** (12 bytes: 4 s-timestamp | 5 random | 3 counter) is the same recipe from 2009 — timestamp-prefix + node-entropy + sequence is *the* convergent design; once you see it, you can read any vendor's ID format like a sentence.

> **Analogy.** Passports. No global queue issues them — each country (worker ID) stamps its code into every number and issues locally; numbers from different countries can't collide *by construction*. A single world passport office (central ticket server) would be perfectly ordered and perfectly jammed. And the issue date printed on the cover? That's the timestamp prefix — sortable at a glance.

## Choosing, by requirement

| Need | Reach for |
|---|---|
| Single DB, no shards yet | `BIGINT AUTO_INCREMENT` — don't import problems you don't have |
| Sharded, standard tooling, sane perf | **UUIDv7** |
| Extreme write rates, 8-byte keys, you run infra | **Snowflake-style** |
| Strict gapless ordering (invoices, cheques — a *legal* property) | central counter, transactional with the insert — accept the bottleneck on this one table; it's the price of the law |
| IDs must not reveal time/volume | v4 UUID (random), or encrypt a structured ID |

(Gapless, strictly-ordered, *and* distributed is the false grail — strict order across machines requires agreeing on order, which is consensus, which is a queue again. Know which property the business actually needs before paying for the wrong one.)

## Build it yourself

1. Re-run Chapter 7's insert benchmark properly: 10M rows with `BIGINT` seq vs UUIDv4 vs UUIDv7 PKs (InnoDB or Postgres+btree). Measure rows/sec over time, final index size, and buffer-pool misses. The v4 curve *degrading as the tree grows* is the whole lesson in one chart.
2. Implement Snowflake: worker-id from config, sequence rollover, clock-regression guard (test by faking the clock backwards — assert it refuses). Push 1M IDs/s on your laptop; verify uniqueness with a bitmap.
3. Implement interval leasing on one MySQL row (`UPDATE counter SET v = v + 1000 RETURNING v` or the SELECT…FOR UPDATE equivalent); kill clients mid-block and confirm gaps-but-never-duplicates.
4. Decode IDs from public platforms' APIs (many are Snowflake-family): extract the timestamp bits, recover posting times. Feel exactly what your IDs will leak.

---

*Sharding spread the data; IDs let any node write. One assignment problem remains: when a* server *appears or vanishes, who owns which keys — without reshuffling the universe?* [→ Chapter 17](17-consistent-hashing.md)
