# 11. Surviving the Crash — WAL, Torn Pages, and Checksums

> **The question.** Your process calls `write()` for a 16 KB page, and the machine loses power mid-call. What is on the disk when it boots? (Hint: not "the old page" and not "the new page".) Now design a database that can be kill-9'd, power-cycled, or kernel-panicked at *any instant* and still come back correct.

## What a crash actually leaves behind

Three lies stand between your `write()` and the platter:

1. **`write()` is not persistence.** It copies bytes into the OS page cache and returns. The OS flushes "eventually". Power loss eats everything not yet flushed. Forcing real persistence requires **`fsync`** — which is brutally expensive (milliseconds), because it waits for the device to confirm. *Durability has a unit price, and it is one fsync.*
2. **Writes are not atomic at your size.** The device guarantees atomicity per **sector** (512 B or 4 KB). Your 16 KB page write is 4 sector writes; power can die after 2 of them. Boot result: half-new, half-old — a **torn page**, internally inconsistent, and *silently* so.
3. **Writes are not ordered.** OS and device reorder queued writes for throughput. You wrote A then B; the disk may persist B and lose A. Any recovery logic that assumes "if B is there, A must be" is broken without explicit barriers (fsync acts as one).

So a crash leaves: an arbitrary prefix of your recent writes, possibly reordered, possibly with one write torn in the middle. Design for *that*.

## Deriving the Write-Ahead Log

The fatal pattern is **update-in-place**: overwriting the only copy means there is an instant where the old version is destroyed and the new one isn't complete. If the crash hits that instant, *neither* version exists. Conclusion: never make your only copy unstable. **Write your intention somewhere safe before touching the real data.**

That somewhere is the **write-ahead log (WAL)**: an append-only file (Chapter 10's favorite shape — sequential, fast) of records like "txn 81: page 14, bytes X→Y". The protocol:

```
1. Append intent record(s) to WAL
2. fsync(WAL)                      ← the durability point
3. Acknowledge commit to the client
4. (later, leisurely) apply the change to the real data structures
5. (periodically) checkpoint: note "everything up to LSN n is applied",
   then truncate the WAL up to n
```

Recovery after any crash: read the WAL from the last checkpoint and **replay** records onto the data files. Replay must be **idempotent** (applying a record twice = once — store "set to Y", not "add 5"), because the crash may have hit *after* step 4 partially happened. With idempotent replay, every crash-instant collapses to the same outcome: acknowledged transactions present, unacknowledged ones absent. The arbitrary-prefix nightmare becomes a single well-defined rule: **fsync'd in WAL = happened; else = never happened.**

Cost: every write is written twice (log + data) — but the log write is sequential, and the data write happens off the latency path. We *moved* the random I/O out of the user's way, paying with bandwidth. And the per-commit fsync gets amortized via **group commit**: 50 transactions arriving within a millisecond share one fsync, turning "1 fsync each" into "1 fsync per batch" — most of the throughput of unsafe mode, with none of the lies.

> **Analogy.** A surgeon's protocol: the operation note is written and countersigned *before* the incision. If the hospital loses power mid-surgery, the next shift knows exactly what was intended and how far things got — because intent was made durable before action, not reconstructed from the wound.

## Torn pages and lies you must detect: checksums

The WAL protects *logical* history. Two physical problems remain.

**Detecting corruption.** A torn page, a cosmic-ray bit flip, a firmware bug — all yield bytes that *look* like data. You cannot fix what you cannot detect, so every serious format ends each record/page with a **checksum** (CRC32 is the workhorse: fast, catches burst errors; it's tamper-*evident* for accidents, not attackers). On every read, verify; on mismatch, treat as absent/corrupt. The WAL's own tail is the canonical user: after a crash, the last record is often half-written — replay walks the log and **stops at the first record whose CRC fails**: that's the exact, provable end of durable history. (Without CRCs, recovery happily replays garbage into your data files.)

**Surviving the torn data page.** Detection isn't enough for in-place engines: the WAL may say "page 14: change bytes X→Y", but replaying that onto a *torn* page 14 patches a page whose other 12 KB are inconsistent. Classic solutions:

- **Full-page writes** (PostgreSQL): the first time a page is touched after a checkpoint, write the *entire page image* into the WAL; replay restores the full image, then applies deltas.
- **Double-write buffer** (MySQL/InnoDB): before updating pages in place, write them as a batch to a scratch area, fsync, then write to their real homes. A torn home-write can be repaired from the scratch copy; a torn scratch-write left homes untouched. Two full copies exist at every dangerous instant.
- **Don't update in place at all** (Chapter 10/12's logs and immutable files): append-only formats reduce the entire torn-write problem to "CRC the records, truncate the bad tail" — one more reason log-structured designs are beloved.

## The dial every system secretly has

Durability is purchased per fsync, so every system exposes — explicitly or by accident — a dial between *speed* and *how much you can lose*:

| Setting | Acknowledge after | Lose on power cut | Use |
|---|---|---|---|
| fsync per commit | device confirms | nothing | money |
| group commit | shared fsync (~ms) | nothing (commits just wait a hair) | default for OLTP |
| fsync every N ops / T ms | page-cache write | last N ops / T ms | metrics, caches, feeds |
| never fsync (replication instead) | memory + peer ack | this *node's* tail; cluster survives | see Chapter 18 |

The last row is the modern twist: durability via **copies on other machines** instead of (or alongside) the local platter. A counter that fsyncs every 1,000 increments and, on recovery, resumes from `last_durable + 1000` (skipping a harmless gap, never repeating) is a perfectly engineered system *if* gaps are acceptable and duplicates are not — the point is to choose your loss window on purpose, in writing, rather than discover it during an outage.

## Build it yourself

1. Write 100 MB to a file and `kill -9` the process at a random moment; inspect what's actually on disk vs what `write()` had returned for. Repeat with `fsync` every 4 KB and compare both the loss window and the throughput (expect ~100× slower).
2. Implement a WAL'd KV store: append CRC'd records, fsync, ack, apply to an in-memory map; snapshot (checkpoint) every 10k ops; truncate the log. Crash-test it in a loop (random kill -9, restart, verify against a shadow model) overnight.
3. Corrupt your WAL deliberately (flip bytes mid-file and at the tail). Verify recovery stops cleanly at the tail tear, and *detects* (refuses) the mid-file flip.
4. Implement group commit: batch all commits arriving within 2 ms into one fsync. Measure commits/sec vs per-commit fsync at 100 concurrent writers — this single trick is why real databases are fast *and* honest.

---

*We can now persist anything without lying. Next: combining the append-only speed of Chapter 10 with the sorted-range power of Chapter 7 — the engine behind Cassandra, RocksDB, and LevelDB.* [→ Chapter 12](12-lsm-trees.md)
