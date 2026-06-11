# 12. LSM Trees and SSTables — Engines Built for Writes

> **The question.** Chapter 10's log-plus-hashmap ingests writes at disk speed but can't answer `scan("user:100".."user:200")`. Chapter 7's B+ tree answers ranges beautifully but every insert is a random-I/O page update. Your telemetry platform needs *both*: a firehose of writes **and** sorted range reads. Resolve the contradiction.

## The contradiction, stated honestly

- Sequential writes ⇒ data lands in *arrival* order.
- Range queries ⇒ data must be readable in *key* order.

One file cannot be ordered by two different things. The escape is to stop thinking in one file: **accumulate writes in RAM (where re-sorting is free), then periodically emit immutable sorted files, and merge them in the background.** That three-part sentence is the entire Log-Structured Merge tree. Everything else is bookkeeping.

## The write path

1. Append the write to a **WAL** (Chapter 11 — RAM forgets, so durability first; fsync/group-commit, ack).
2. Insert into the **memtable** — an in-memory *sorted* structure (skip list or red-black tree), where insertion in key order costs O(log n) pointer work, no I/O.
3. When the memtable reaches a few dozen MB, freeze it, open a fresh one, and flush the frozen one to disk **as a single sequential write**: an **SSTable** (Sorted String Table) — an immutable file of key-value pairs in sorted order, with a sparse index of every ~64th key (binary-search the sparse index in RAM, read one block) and per-file metadata (min/max key, bloom filter — next chapter).

Every byte that ever hits disk does so sequentially: WAL appends and whole-file SSTable flushes. The disk never seeks on the write path. That is the speed.

## The read path — and the debt accruing

A key may now live in: the memtable, the flushing memtable, or *any* SSTable (newest version wins; deletes are **tombstones**, Chapter 10's trick, so a delete can mask an older value below it). So a read checks newest→oldest until it finds the key. As SSTables pile up, reads degrade — every flush adds one more place to look. This is **read amplification**, and it's the loan the write path took out.

Two mitigations:

- **Per-SSTable filters and ranges:** skip any file whose `[min,max]` excludes the key; ask each remaining file's **bloom filter** "could this key be here?" — "definitely not" skips the file with zero I/O. Point reads then touch ~1 file. (Chapter 13 derives the filter.)
- **Compaction:** background merge of SSTables. Because inputs are sorted, a **k-way merge** (heap over k file cursors) streams them into one new sorted file — sequential read, sequential write, dropping overwritten versions and expired tombstones. Compaction is the system *paying down* read debt with background I/O.

> **Analogy.** A restaurant during rush hour: orders are slapped onto a spike in arrival order (memtable + WAL) — nobody alphabetizes during the rush. Each lull, the spike is transcribed into a neat sorted sheet (flush). Each night, sheets merge into the master ledger (compaction). Look up a dish mid-evening and you check the spike, then tonight's sheets, then the ledger — newest first.

## Compaction strategies: choosing your amplification

You can't dodge the debt, only choose its currency. The two classic schedules:

- **Size-tiered:** merge ~4 similar-sized files into one bigger file; repeat as sizes grow. Minimal rewriting (**low write amplification**), but many overlapping files can coexist (**high read & space amplification** — a key may have versions in many files; space can transiently double).
- **Leveled:** organize into levels L1, L2, … each 10× larger, *non-overlapping within a level*; a key exists at most once per level. Reads touch ≤ one file per level (**low read amp**), tombstones die promptly (**low space amp**) — but keeping levels disjoint means rewriting overlapping chunks repeatedly (**write amplification ~10× per level descended**).

Write-heavy logs/telemetry lean size-tiered; read-heavy serving stores lean leveled. SSDs make this concrete: write amplification isn't just lost throughput, it's flash *lifespan*.

## The RUM conjecture — the law you've been feeling

Every access method juggles **R**ead, **U**pdate (write), and **M**emory/space overheads — and the conjecture, borne out across decades of designs, is that you can optimize two only by sacrificing the third:

| Structure | Read | Write | Space | Sacrificed |
|---|---|---|---|---|
| B+ tree (Ch. 7) | ✦ great | random in-place updates | in-place, tidy | **U** |
| Bitcask log (Ch. 10) | ✦ point reads | ✦ pure appends | dead versions until merge | **M** (and ranges) |
| LSM tree | tunable via compaction | ✦ sequential | tunable | the *balance dial* |
| Bloom-assisted anything | ✦ | — | tiny extra | exactness (Ch. 13) |

The LSM tree's real contribution isn't beating the trade-off — it's making the trade-off *adjustable at runtime* via compaction policy. When an interviewer asks "LSM or B-tree?", the first-principles answer is a question back: *whose amplification can this workload afford?* Write-mostly with occasional scans → LSM. Read-mostly point-and-range serving → B+ tree. (And note with a smile: inside almost every "NoSQL vs SQL" debate is just this table wearing a marketing costume.)

## Where you've already met it

RocksDB/LevelDB (embedded in everything from Kafka Streams state stores to blockchains), Cassandra/ScyllaDB, HBase, InfluxDB, Lucene's segment model (Chapter 22 — search indexes are LSM trees over posting lists). Once you can see the memtable/flush/compact rhythm, you'll spot it across half of modern infrastructure.

## Build it yourself

1. Implement the skeleton: WAL → sorted memtable (use a `TreeMap`) → flush at 4 MB to an SSTable (sorted records + sparse index) → reads check memtable then SSTables newest-first with min/max skipping.
2. Add tombstones. Prove with a test: write k, flush, delete k, flush, read k → "not found", even though an old SSTable still contains it.
3. Implement k-way merge compaction with a heap; verify version/tombstone resolution; measure read latency at 1, 5, 20 SSTables before vs after compacting.
4. Benchmark your engine vs your Chapter 10 store vs SQLite: 10M sequential-ish writes, then 10k random point reads, then 100 range scans. Three engines, three RUM corners — watch the triangle come alive.

---

*Our read path leaned on a magic question: "could this key be in this file?" answered with almost no memory and no I/O. Time to build that oracle.* [→ Chapter 13](13-bloom-filters.md)
