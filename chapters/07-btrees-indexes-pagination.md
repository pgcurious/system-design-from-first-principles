# 7. B+ Trees, Indexes, and the Pagination Trap

> **The question.** `SELECT * FROM orders WHERE customer_id = 8841` takes 1.8 seconds on 50 million rows. You add an index and it takes 3 milliseconds — a 600× speedup from one statement. What physical reality did that statement change? And why does page 1 of your order history load in 5 ms while page 4,000 takes 9 seconds *with the same index*?

## Start from the disk, not the algorithm

Storage is read in fixed-size blocks (a database **page**, typically 8–16 KB), and the costs are lopsided: fetching one page is the expensive unit; scanning bytes *within* a fetched page is nearly free. So the only question that matters for read speed is: **how many pages must I touch?**

Without help, `WHERE customer_id = 8841` must touch *every* page of the table — 50M rows ≈ hundreds of thousands of pages — because any row could match. 1.8 seconds is just that arithmetic. An index is a structure that answers "which few pages?" while itself costing only a few page reads.

## Deriving the B+ tree

We want, on disk: point lookups, **range scans** (`BETWEEN`, `ORDER BY … LIMIT`), inserts, deletes. Consider the candidates:

- **Hash table** — O(1) lookups, but keys are scattered; ranges are impossible. (Fine for pure KV — Chapter 10.)
- **Sorted array** — binary search is O(log₂ n) page touches… log₂(50M) ≈ 26 page reads, and inserting into the middle rewrites half the file.
- **Binary search tree** — fixes inserts, but each node visit is one page touch for *one* comparison. Depth 26 = 26 disk reads. The shape of the tree fights the shape of the disk.

The fix is to match the tree's node size to the disk's natural unit: **make each node a full page, holding hundreds of keys**. A 16 KB node fits ~300–1,000 separator keys, so the fan-out is hundreds, and the depth becomes log₃₀₀(50M) ≈ **3**. Three or four page touches to find any row among billions — and the top levels (root + level below) are so few pages they live permanently in RAM, so it's often 1–2 *actual* disk reads.

The **B+** refinement: interior nodes hold only routing keys; *all* data pointers live in the leaves, and the leaves are chained left-to-right in sorted order. So a range query is: descend once (3 hops), then **walk the leaf chain sequentially** — and sequential reads are the disk's favorite food (Chapter 10 quantifies this). Lookup, range, and ordered iteration all fall out of one structure. That's why nearly every relational engine puts a B+ tree under nearly everything.

> **Analogy.** A dictionary. Thumb-tabs (root), guide words atop each page (interior), entries in order (leaves). You never read a dictionary page by page to find "marmot" — and once there, "marmoset" is adjacent for free.

## What an index really is — and what it costs

A **secondary index** on `customer_id` is a *second* B+ tree, sorted by `customer_id`, whose leaves contain not the row but a *pointer to it* — in InnoDB, the primary key value; in Postgres, a physical tuple address. Two consequences engineers rediscover the hard way:

1. **The double hop.** Find matches in the index (3 hops), then fetch each actual row via its pointer (another 3-ish hops *per row*, scattered randomly). 200 matching orders ≈ 600+ page touches. If the query only needs columns the index already contains, the engine skips the second hop entirely — a **covering index**, and the single cheapest query-tuning trick that exists (`INDEX(customer_id, created_at, status)` answering `SELECT created_at, status …`).
2. **Writes pay for reads.** Every INSERT/UPDATE/DELETE must update *every* index on the table — each one a 3-hop descent plus possible **page splits** (a full leaf splits in two, possibly cascading upward). Five indexes ≈ six B+ tree updates per write. Indexes are not free metadata; they are full data structures you've agreed to maintain forever. This read/write tension is a law, not an accident — Chapter 12 names it (RUM) and shows the other end of the trade.

Composite indexes have one rule worth tattooing: **leftmost prefix**. `INDEX(a, b, c)` is one tree sorted by `a`, then `b`, then `c` — it accelerates `WHERE a=…`, `WHERE a=… AND b=…`, but does *nothing* for `WHERE b=…` alone, exactly as a dictionary sorted by surname-then-firstname can't find "everyone named Priya" quickly. Equality columns first, then the range/sort column; check what the engine chose with `EXPLAIN` — the plan, not your intention, is what runs.

## The pagination trap

Now the second mystery. The classic pagination:

```sql
SELECT * FROM orders WHERE customer_id = 8841
ORDER BY id LIMIT 20 OFFSET 80000;     -- "page 4,001"
```

`OFFSET 80000` does not *skip* 80,000 rows — there is no machinery to teleport 80,000 entries forward in a B+ tree. The engine **finds, reads, and discards** 80,000 rows, then returns 20. Page n costs O(n). Early pages are instant; deep pages crawl; a crawler walking your catalog to page 50,000 performs O(n²) total work, and "my pagination endpoint is killing the database" lands on your desk.

The fix is to replace *position* with *position-in-the-tree*: remember the last key you saw, and ask for what comes after it — a **cursor** (keyset pagination):

```sql
SELECT * FROM orders
 WHERE customer_id = 8841 AND id > :last_seen_id
 ORDER BY id LIMIT 20;
```

`id > :last_seen_id` is a B+ tree *seek* — 3 hops to the exact spot, then read 20 adjacent leaf entries. Every page costs the same as page one. The API returns an opaque `next_cursor` token (encode the last key) instead of page numbers. The trade: no "jump to page 73", and the sort key must be **unique and stable** (tie-break with `(created_at, id)`, encoding both in the cursor — otherwise rows that share a timestamp are skipped or repeated at page boundaries). Every serious feed API — timelines, commit logs, object listings — is keyset pagination under the hood.

## Build it yourself

1. Load 10M synthetic orders. Run the `customer_id` query with no index, with a plain index, and with a covering index. Read `EXPLAIN (ANALYZE)` for each until every number in it makes sense.
2. Measure write cost: bulk-insert 1M rows into a table with 0, 1, 3, 5 secondary indexes. Plot inserts/sec. (Keep this result for Chapter 16's UUID discussion.)
3. Benchmark `OFFSET` vs keyset at offsets 0, 10k, 100k, 1M. Plot latency vs depth — one line flat, one line linear.
4. Build composite-index intuition: `INDEX(status, created_at)` vs `INDEX(created_at, status)` for `WHERE status='paid' AND created_at > now()-'7 days'`. Predict which wins, then verify, then explain the loser's plan.

---

*A 3-hop tree is fast, but RAM is faster. Next: what to keep in memory when memory is the scarcest thing you own.* [→ Chapter 8](08-cache-eviction.md)
