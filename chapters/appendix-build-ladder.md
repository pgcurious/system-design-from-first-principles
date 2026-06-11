# Appendix — The Build Ladder

Reading about systems is acquaintance; building them is friendship. This appendix collects the book's projects into one graded ladder. Every project produces a **measurement** — a number, a graph, a before/after — because numbers are how you argue with your own intuition. Default stack suggestion: any language you're fluent in, one local SQL database, Docker for the multi-node rungs.

## Rules of the ladder

1. **Measure, don't admire.** A project is done when it yields its number (throughput, p99, hit rate, error %, bytes), not when it runs.
2. **Crash everything.** `kill -9` is a unit test. If you didn't kill it, you don't know it recovers.
3. **Write the README.** Three paragraphs: what you built, the number you measured, what surprised you. The surprise is the learning, serialized.

---

## Rung 1 — Weekend projects (each ≈ 4–8 hours)

| # | Project | Chapter | Your number |
|---|---|---|---|
| 1 | Connection pool from a bounded blocking queue; leak detection; Little's-Law sizing validated by load test | 2 | p99 vs pool size knee |
| 2 | Status updates four ways: short poll, long poll, SSE, WebSocket against a mocked 60 s job | 3 | requests per completed job, each way |
| 3 | Lost-update reproducer: 2 threads × 1M increments; fix with mutex, CAS, striped counter, single writer | 4 | ops/sec at 1/4/16 threads, each fix |
| 4 | Seat-booking under contention: pessimistic vs optimistic, uniform vs hot-seat load | 5 | throughput crossover point |
| 5 | Isolation-anomaly zoo: reproduce dirty/non-repeatable/phantom/write-skew in two terminals; catch `40001` and retry | 6 | which level kills which anomaly |
| 6 | `OFFSET` vs keyset pagination on 10M rows | 7 | latency at depth 0 / 10k / 1M |
| 7 | O(1) LRU and LFU, property-tested; replay a Zipf trace with a mid-trace sequential scan | 8 | hit-rate damage from the scan |
| 8 | Sequential vs random I/O benchmark on your own SSD | 10 | the ratio |
| 9 | Bloom filter with measured FP-rate vs bits/key, raced against the formula | 13 | bits/key for your 1% |
| 10 | Single-register Flajolet–Martin, then bucketed HLL | 24 | error vs √m |
| 11 | GeoHash encode/decode + neighbors from raw bit-twiddling | 25 | recall with vs without the 8 neighbors |

## Rung 2 — One-week projects (each ≈ 20–40 hours)

| # | Project | Chapter | Your number |
|---|---|---|---|
| 12 | WAL'd KV store: CRC'd records, fsync policies, checkpoint/truncate, overnight crash-loop | 11 | loss window per fsync policy |
| 13 | Bitcask store: keydir, tombstones, sealed files, merge/compaction, hint files | 10 | restart time with/without hints |
| 14 | Counter service rungs: per-event UPDATE → clock batch → two-maps swap; kill -9 under load | 14 | DB writes/sec collapse per rung |
| 15 | ID generators: Snowflake (clock-regression guard) + interval leasing; UUID v4 vs v7 vs bigint PK insert benchmark | 16 | rows/sec degradation curve, v4 |
| 16 | Consistent-hash ring with vnodes; kill a node under load | 17 | per-survivor load spike, vnodes 1 vs 200 |
| 17 | SQL message queue: `SKIP LOCKED` claims, leases, DLQ, idempotent consumers; convoy demo without `SKIP LOCKED` | 20 | claims/sec, with vs without |
| 18 | SQL log broker: partitions, consumer-group bookmarks, replay; per-key ordering proof at 8×8 | 20 | max msgs/sec before the DB taps out |
| 19 | Inverted index + TF-IDF/BM25 over a public corpus; judged queries | 22 | precision@10, boolean vs BM25 |
| 20 | Fuzzy + phonetic search over your own contacts: BK-tree, trigram filter-verify, Metaphone-style codes | 23 | % vocabulary touched at k=1,2 |
| 21 | Signed-URL "edge": HMAC validation service + pre-signed direct-to-storage upload (MinIO), multipart with a failed part | 9 | API bytes proxied: before vs after |

## Rung 3 — One-month systems (compose everything)

**22. A replicated, sharded KV store** *(Chapters 10–12, 15–18)* — Bitcask or LSM engine per node; consistent-hash placement with vnodes; async replication to R successors; LSN-token read-your-own-writes; live reshard via the 5-step playbook. Numbers: writes/sec/node; cutover pause ms; RPO on primary kill.

**23. A distributed task scheduler** *(Chapters 20–21)* — jobs table, poller fleet with leases + heartbeats, cron recurrence, three misfire policies, idempotency keys, DLQ, SLA dashboard; chaos-kill workers and pollers hourly. Numbers: fire-latency p99 under chaos; duplicates caught by idempotency layer.

**24. A search service** *(Chapters 12–13, 22–23)* — segment-based inverted index (flush, merge, tombstones, per-segment bloom filters), BM25, fuzzy + phonetic layers, NRT ingestion from a CDC/outbox feed. Numbers: docs/sec ingest; visibility lag; precision@10 per forgiveness layer.

**25. A proximity dispatch platform** *(Chapters 14–15, 17, 25)* — driver pings into geohash-sharded sorted sets; 9-cell radius search + rank; trie-counter zoom layer; engineered hot-cell mitigation; counters via two-maps batching. Numbers: updates/sec; search p99; hot-shard headroom after the split.

**26. The wallet that survives** *(Chapters 5–6, 11, 18–20)* — double-entry transfers with idempotent saga + outbox; semi-sync replica failover drills with epoch fencing; reconcile under week-long fault injection to **zero** money created or destroyed. Number: discrepancies after 10⁶ chaotic transfers (target: 0).

---

## The meta-exercise

After each project, write one paragraph answering: **which constraint from the Preface (physics, math, economics, people) did I just feel personally?** When you can name the constraint behind every design reflex you have, you've stopped memorizing system design — you're deriving it. That was the whole point.

*— Pradipta & Claude*
