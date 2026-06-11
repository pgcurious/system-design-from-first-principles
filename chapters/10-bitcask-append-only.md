# 10. Append-Only — Bitcask and the Speed of Sequential I/O

> **The question.** Build a key-value store that sustains hundreds of thousands of writes per second *on one ordinary machine*, never loses an acknowledged write, and reads any key with at most one disk access. You may not buy more RAM than the keys (not values) need. Sounds impossible; it shipped decades ago, and you can write it in a weekend.

## The one benchmark that explains storage engines

Measure a disk two ways: random 4 KB writes scattered across the device, and the same total bytes appended end-to-end.

- **Spinning disk:** random ≈ 100–200 ops/s (each op pays a mechanical seek, ~5–10 ms); sequential ≈ 100–200 **MB/s**. Three to four orders of magnitude apart.
- **SSD:** no moving parts, but the gap survives — sequential ≈ several GB/s vs random IOPS that are good-but-bounded, and small scattered writes trigger **write amplification** (flash erases in large blocks; modifying 4 KB inside a block means relocating its neighbors) plus garbage-collection stalls.

So the single most consequential storage decision is: **will I write where the data "belongs" (in place, random), or where the disk is fastest (at the end, sequential)?** Update-in-place keeps data tidy but pays random-I/O prices and corruption risk (Chapter 11). The alternative:

**Never modify. Only append.** The current value of a key is simply *the last entry written for it*. An update is an append; a delete is an appended **tombstone** marker. The data file becomes a chronological log of everything that ever happened.

> **Analogy.** A shopkeeper's daily ledger. Nobody erases line 14 when a customer returns an item — you write a new correcting line at the bottom. Writing at the bottom of the current page is instant; the "current truth" is the latest line about any given item. Once a year, you open a fresh ledger carrying forward only the closing balances — hold that thought.

## From log to database: the in-memory index

A log alone reads at O(file size). The fix (this is the Bitcask design, originally built for Riak): keep a **hash map in RAM** from every key to the location of its latest value:

```
keydir: key → (file_id, offset, value_size)
```

- **put(k, v):** append `[crc | timestamp | klen | vlen | k | v]` to the active file; update `keydir[k]` to the new offset. One sequential write + one O(1) map update. *This is why writes fly.*
- **get(k):** look up the offset in RAM, then **one** `pread` at exactly that position. One disk access per read — the requirement, met by construction.
- **delete(k):** append a tombstone; remove from keydir.

The memory bill is the design's signature: RAM proportional to **number of keys** (key + ~32 bytes of pointer each), not data size. A billion small keys with huge values fits comfortably; a workload of trillions of tiny keys does not — know which one you have before choosing this engine.

## Compaction: paying the debt

Appending forever means old versions and tombstones accumulate — the log grows without bound even if the *live* data doesn't. The ledger's "fresh book each year" move:

1. Writes go to the **active file**; when it reaches a size cap (say 1 GB), seal it (immutable forever) and open a new one.
2. A background **merge** reads sealed files and writes a new compacted file containing *only each key's latest live value*, dropping overwritten versions and tombstoned keys; then it atomically swaps in the new file, updates keydir offsets, and deletes the old files.
3. Alongside each merged file, write a **hint file** — a compact listing of `(key, offset)` pairs — so a restart can rebuild the keydir by reading small hint files instead of scanning every data file.

Costs to respect: merge consumes I/O bandwidth that competes with foreground traffic (schedule and throttle it); transient disk usage doubles during a merge; and crash-during-merge must be safe (it is, if the swap is the last atomic step — old files remain truth until then). **Space amplification traded for write speed** — the same bargain Chapter 12's LSM trees make, with more machinery.

Restart recovery, by the way, is the whole durability story working as designed: replay the data (or hint) files, rebuild keydir. The disk was always the truth; RAM was always just an index of it. Chapter 11 adds the checksums that make replay trustworthy after an unkind crash.

## What this design refuses to do

There is no order in a hash map. `get_range("user:100".."user:200")`, "smallest key", "iterate sorted" — all impossible without scanning everything. Bitcask trades **range queries** away for raw simplicity and speed; the dictionary you can grep is the one you keep in CSV, not in a hash-indexed log. When you need sorted iteration *and* append-only write speed, you need a structure that keeps sorted runs on disk — that is exactly the LSM tree, two chapters from here.

| Property | Bitcask-style log + hash index |
|---|---|
| Write | One sequential append — superb |
| Point read | One disk access — superb |
| Range scan | Not supported |
| RAM | O(#keys) — the binding constraint |
| Crash recovery | Replay/hints; bounded and simple |
| Background cost | Merge I/O; 2× transient space |

## Build it yourself

1. Run the benchmark that motivates everything: time 1 GB written as 4 KB random writes vs one sequential stream, on your own SSD (`fio`, or a 40-line program with `O_DIRECT`/`FileChannel`). Compute the ratio; keep it taped above your desk.
2. Implement the store: append + keydir + get + tombstones. Crash it (kill -9) mid-run and rebuild the keydir by scan on restart.
3. Add sealed files, merge/compaction, and hint files. Verify: load 10M keys, overwrite 90% repeatedly, merge, and confirm disk usage collapses while every key still reads correctly.
4. Measure restart time at 10M keys with and without hint files. Then implement `get_range` by brute force and feel *why* Chapter 12 exists.

---

*We claimed "never loses an acknowledged write." A power cut 200 microseconds into an append tests that claim. Next: what crashes actually do to disks, and the machinery of surviving them.* [→ Chapter 11](11-crash-safety.md)
