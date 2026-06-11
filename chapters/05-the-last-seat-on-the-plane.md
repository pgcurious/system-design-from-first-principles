# 5. The Last Seat on the Plane — Pessimistic and Optimistic Locking

> **The question.** Online check-in is open. Seat 14C is the last window-adjacent seat, and two passengers tap **Confirm 14C** within the same 10 ms. Exactly one must win, the other must get a clear "seat taken, pick another" — and the system must also survive 180 passengers hammering a 180-seat map during the boarding rush. Design it both ways, and know when each way wins.

## Name the race precisely

Both request handlers run the same three logical steps: **read** the seat's state (`free`), **decide** it's assignable, **write** (`assigned to user X`). That's read–modify–write across two SQL statements with user-scale time in between — Chapter 4's lost update, now worth money. Both passengers read `free`; both write; the second write silently overwrites the first. Two boarding passes, one seat, and the database never raised an error, because each transaction was individually valid.

Concurrency control has exactly two philosophies, and every system you'll ever meet picks one per situation:

- **Pessimistic** — assume conflict is likely; *prevent* it by making others wait.
- **Optimistic** — assume conflict is rare; *detect* it after the fact and retry the loser.

## Way 1 — Pessimistic: lock first, think second

```sql
BEGIN;
SELECT status FROM seats
 WHERE flight_id = 'AI302' AND seat_no = '14C'
 FOR UPDATE;                       -- exclusive row lock; competitors now BLOCK here
-- if status = 'free':
UPDATE seats SET status='held', user_id=:u WHERE flight_id='AI302' AND seat_no='14C';
COMMIT;                            -- lock released
```

`FOR UPDATE` makes the read itself acquire the row's write lock. Passenger B's identical `SELECT … FOR UPDATE` arrives 4 ms later and simply *waits* at the database until A commits — then reads the truth (`held`), and the app says "taken". The race is gone because the read-decide-write sequence became a critical section, serialized per row.

The discipline that makes this safe:

1. **Never hold the lock across human time.** Lock inside one short transaction triggered by the tap — not from "page opened" to "payment done". A user who locks 14C and goes to dinner would freeze the seat for everyone. If the product needs a temporary hold (most airlines do), model it as **data with a lease** — `status='held', expires_at = now()+5min` — not as a database lock. Locks are for milliseconds; holds are for minutes; the two are different machinery.
2. **Lock in a fixed order.** The moment a transaction locks *several* rows (couple booking 14C *and* 14D), two transactions locking in opposite orders can each hold one seat and wait forever for the other: **deadlock**. Four conditions make one (mutual exclusion, hold-and-wait, no preemption, circular wait); break the cycle by always acquiring locks in a global order — sort by seat number, lock 14C before 14D in *every* code path. Databases do detect cycles (they build a waits-for graph and kill a victim), but a deadlock error you must handle is strictly worse than one you've made impossible.
3. **Bound the wait.** A lock queue under load is latency; set `lock_timeout` so a stuck transaction fails fast (back-pressure again, Chapter 2).

**Cost model:** every contender pays the queueing cost even when there would have been no conflict. Throughput on one hot row is capped at roughly `1 / lock-hold-time`. Hold for 10 ms → ~100 assignments/sec per row, *no matter how big your cluster is*. Pessimism serializes; that is both its guarantee and its bill.

## Way 2 — Optimistic: act, then verify

Add a `version` column (or use any state you read as its own witness):

```sql
SELECT status, version FROM seats WHERE flight_id='AI302' AND seat_no='14C';
-- app sees: free, version = 7. Decide. Then:
UPDATE seats
   SET status='held', user_id=:u, version = 8
 WHERE flight_id='AI302' AND seat_no='14C' AND version = 7;
-- driver returns affected-rows:
--   1 → you won;  0 → someone changed it since you read; reload & retry/report
```

No lock is held during the read or the thinking. The `WHERE version = 7` makes the write *conditional on the world not having moved* — the database evaluates condition-and-update atomically under its ordinary row latch. This is **compare-and-swap** (Chapter 4, Rung 2) implemented in SQL. Same idea everywhere: HTTP `If-Match`/ETags, DynamoDB conditional writes, Kubernetes `resourceVersion`, Elasticsearch `_seq_no`.

**Cost model:** conflicts cost a wasted round (read + failed write + retry), but *non-conflicting* operations never wait at all. With low contention, optimistic wins decisively — no queueing, no lock manager traffic, no deadlocks (a failed CAS just retries; nothing ever *holds* anything while waiting). With brutal contention, it degrades into a retry storm: 100 contenders, one winner, 99 retries, then 98… — O(n²) wasted work while pessimism would have formed one orderly O(n) queue.

> **Analogy.** Pessimistic is the clothing-store trial room: take the garment in, lock the door; everyone else queues, even if they wanted a different size all along. Optimistic is grabbing it off the rack and checking at the till whether the last one was already sold to someone faster — usually instant, occasionally a walk of shame back to the rack.

## The crossover, quantified

Let `p` = probability a given attempt conflicts, `W` = lock wait+hold cost, `R` = cost of one optimistic retry round. Pessimistic pays ~`W` always; optimistic pays ~`p × R / (1-p)` in expectation. The rule of thumb that falls out:

| Contention on one row | Winner |
|---|---|
| < ~10% conflict rate (most CRUD, most seats most of the time) | **Optimistic** — wait-free fast path |
| > ~30–50% (the *last* seat, flash-sale SKU, hot counter) | **Pessimistic** — orderly queue beats retry storm |
| Pathological (thousands/sec on one row) | **Neither** — redesign: queue the writes behind a single writer (Chapter 14, 20) or partition the contention away (Chapter 15) |

Production seat maps usually blend: optimistic (or lease-based holds) for the open map where 180 people pick 180 different seats, and the database's row atomicity as the final referee on each individual seat. The deep lesson: locking strategy is a function of *measured contention*, not taste — so measure it (failed-CAS rate, lock-wait time) and be willing to switch.

## Build it yourself

1. Build the seat-booking service (180 seats, one flight) and slam it with 500 concurrent users requesting *random* seats. Implement pessimistic and optimistic variants; measure throughput, p99, and (optimistic) retry counts.
2. Re-run with all 500 users requesting *the same seat*. Watch optimistic throughput collapse and pessimistic form a queue. Find your crossover percentage.
3. Cause a real deadlock: two sessions, two rows, opposite lock order, by hand in two terminal windows. Read the database's deadlock report until it makes sense. Then fix it with ordered locking and prove it can't recur.
4. Add a 5-minute *hold* with `expires_at` and a sweeper. Now kill the app mid-flow and verify no seat stays frozen — leases, not locks, survive crashes.

---

*Locks decide who writes. The next question is what everyone else is allowed to* see *while writes are in flight.* [→ Chapter 6](06-isolation-levels.md)
