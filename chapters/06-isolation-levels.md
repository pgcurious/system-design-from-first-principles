# 6. What Your Database Actually Promises — Isolation Levels

> **The question.** Your payments report ran *during* end-of-day settlement and showed ₹4.2 crore; finance re-ran it five minutes later and got ₹4.7 crore. No write was wrong, no transaction failed. What did the report actually *read* — and what dial controls it?

## Isolation is a spectrum, not a switch

The "I" in ACID promises transactions behave *as if* they ran alone. Taken literally — **serializability**: the outcome equals *some* one-at-a-time ordering — this is expensive, so databases sell cheaper grades of the truth. The grades are defined by which **anomalies** (specific interleaving bugs) they permit. Derive the anomalies first; the levels are then just a menu of which bugs you've agreed to tolerate.

**Dirty read** — T2 reads a row T1 has written *but not committed*. T1 rolls back; T2 acted on data that never existed. (Report counts a payment that gets rolled back.)

**Non-repeatable read** — T2 reads a row; T1 updates+commits; T2 re-reads the same row inside the same transaction and gets a different value. Any multi-step computation (sum now, ratio later) silently mixes two worlds.

**Phantom read** — T2 runs `WHERE amount > 1000` twice; T1 *inserts* a new qualifying row in between. No existing row changed, yet the *set* changed. Aggregates and invariants over ranges ("no more than 3 cards per user") are the victims.

**Lost update** — Chapter 4/5's bug: two read-modify-writes interleave; one overwrite wins.

**Write skew** — the subtle one. Rule: at least one doctor must stay on call. Two doctors each run: *read* count of on-call doctors (sees 2 — fine), *update own row* to off-call. Each transaction touched **different rows**; no write-write conflict ever occurred; both commit; zero doctors on call. The constraint lived across *both* reads, and nobody re-checked it. Lock-free snapshot systems allow this; only true serializability (or an explicit materialized constraint) catches it.

## The menu

| Level | Dirty read | Non-repeatable | Phantom | Typical mechanism |
|---|---|---|---|---|
| Read Uncommitted | allowed | allowed | allowed | nothing (rarely used) |
| **Read Committed** | — | allowed | allowed | read latest *committed* version; each statement gets a fresh snapshot |
| **Repeatable Read / Snapshot** | — | — | mostly — (engine-dependent) | one consistent **snapshot** for the whole transaction (MVCC) |
| Serializable | — | — | — | predicate/range locks (2PL) or snapshot + conflict detection (SSI) |

Defaults you should know cold: **PostgreSQL → Read Committed; MySQL/InnoDB → Repeatable Read; Oracle/SQL Server → Read Committed.** Most engineers have never run at any other level — which means most systems' real correctness story is "Read Committed plus the explicit locks/CAS we added in Chapter 5". That's a legitimate strategy; it's just better to *know* you're on it.

## How it's implemented: readers vs writers, resolved by copies

The naive implementation of isolation is locks on everything — readers block writers, writers block readers, throughput dies. The modern answer is **MVCC (multi-version concurrency control)**: an update doesn't overwrite — it creates a *new version* of the row stamped with its transaction ID, and old versions linger. A transaction reads the newest version visible to *its snapshot* — the set of transactions committed before it began.

Consequences worth carrying around:

- **Readers never block writers; writers never block readers.** Your gigantic analytics query and the OLTP stream coexist. (Writers still block writers on the same row — that's Chapter 5's territory.)
- Old versions pile up and must be garbage-collected (Postgres `VACUUM`, InnoDB purge of undo logs). A long-running transaction pins history → bloat. The "harmless" 6-hour report can bloat a write-heavy table badly.
- **Snapshot ≠ serializable.** Snapshot isolation gives every transaction a perfectly consistent *frozen world* — and write skew sails straight through, because the two doctors' frozen worlds were each internally consistent.

> **Analogy.** MVCC is a newspaper, not a window. Everyone who picks up the 6 AM edition sees the same coherent world all day, no matter what happens outside — wonderfully consistent, quietly out of date, and two people acting on the same edition can each make a decision that's only valid if the other doesn't.

## Answering the opening question

The report ran at Read Committed: each statement saw the latest committed state, so a multi-statement aggregate stitched together moments separated by hundreds of settlement commits — ₹4.2 crore was a sum across *several different instants*. Fixes, in increasing strength: run the report in a Repeatable Read/snapshot transaction (one instant, one truth); or compute from an immutable event log (Chapters 14, 20); or — for the doctor-style invariants — Serializable, accepting that some transactions will be rejected and must retry.

That last clause is the operational signature of Serializable: under SSI (Postgres), you don't wait more — you receive `40001 serialization_failure` and **retry the transaction**. Code written for Serializable must have a retry loop; code with a retry loop is code whose transactions must be safely re-runnable (idempotent reads, no side effects before commit). Isolation level choices leak into application structure.

## Choosing, practically

- Default to your engine's default; **add explicit `FOR UPDATE` / CAS at the few places money or inventory changes hands** (Chapter 5). This is the 95% answer in OLTP shops.
- Multi-read reports, exports, invariant checks → run that transaction at Repeatable Read / snapshot. Cheap and surgical.
- Cross-row invariants (doctor problem, "sum of balances ≥ 0") → Serializable for those transactions, with retries — or redesign so the invariant lives in one row (a materialized `on_call_count` you CAS) and Chapter 5 machinery suffices.
- And remember isolation is *per-connection state*: a `SET TRANSACTION ISOLATION LEVEL` left on a pooled connection (Chapter 2) leaks into the next borrower. Set it transactionally, not session-wide.

## Build it yourself

1. Two terminal sessions. Reproduce each anomaly by hand at Read Uncommitted/Read Committed: dirty read (where supported), non-repeatable read, phantom. Then raise the level and watch each vanish.
2. Reproduce **write skew** on Postgres at Repeatable Read (two doctors table), then re-run at Serializable and catch error `40001`. Write the retry loop.
3. Open a transaction, leave it idle, and run a heavy update workload on the side; watch table/undo bloat grow (`pg_stat_activity`, `SHOW ENGINE INNODB STATUS`). Long transactions are not free even when "doing nothing".
4. Measure throughput of the same mixed workload at Read Committed vs Serializable. Quantify what the strongest promise costs *on your hardware*.

---

*So far the database had one job: be correct on one machine. Next we make reads fast — and meet the data structure carrying nearly every query you've ever run.* [→ Chapter 7](07-btrees-indexes-pagination.md)
