# 4. Why `count++` Loses Updates

> **The question.** Two threads each increment a shared counter 1,000,000 times. The final value should be 2,000,000. You get 1,438,201. No exception was thrown; nothing "failed". Where did half a million increments go — and what does this teach us that scales all the way up to distributed databases?

## One line of code is three machine steps

`count++` compiles, on every mainstream CPU, into the shape:

```
LOAD   r1 ← memory[count]     ; read
ADD    r1 ← r1 + 1            ; modify
STORE  memory[count] ← r1     ; write
```

**Read–modify–write.** Three steps, and the operating system's scheduler — or the other CPU core, which needs no scheduler at all to run truly simultaneously — is free to interleave another thread's steps between yours:

```
T1: LOAD  r1 ← 500
T2: LOAD  r2 ← 500        ← reads the SAME value
T1: ADD   r1 ← 501
T2: ADD   r2 ← 501
T1: STORE count ← 501
T2: STORE count ← 501     ← overwrites; one increment vanishes
```

This is the **lost update**, the original sin of concurrency. Both threads did everything right *locally*; the interleaving destroyed an update *globally*. Note what it isn't: it isn't a crash, a deadlock, or an error you can catch. It's silent arithmetic corruption, which is why concurrency bugs survive code review and test suites — small interleaving windows need real load to hit.

Worse: adding caches per core, store buffers, and compiler reordering, the window isn't even the neat three steps above. Without explicit synchronization, one thread's write may simply *not be visible* to another for a while (the visibility problem — in Java, what `volatile` addresses). Atomicity and visibility are separate diseases; we need cures for both.

> **Analogy.** Two clerks maintain one ledger by each photocopying the page in the morning, working on their copies, and pasting their page back in the evening. Whoever pastes last, wins. The ledger doesn't record that anything was lost — it just shows the second clerk's arithmetic.

## The ladder of fixes

Every cure for a race is one of three strategies: **don't share, take turns, or make the three steps one step.**

**Rung 0 — Don't share.** Give each thread its own counter; sum at the end (`LongAdder` in Java does exactly this, with per-cell counters to dodge contention). No sharing, no race. This is also — jumping ahead — the philosophical basis of sharding (Chapter 15) and of Kafka partitioning (Chapters 14, 20): *partition the state so that each piece has a single writer.* The cheapest synchronization is the synchronization you architected away.

**Rung 1 — Take turns: the mutex.** Wrap the three steps in a lock; only one thread inside at a time.

```java
synchronized (lock) { count++; }
```

Correct, general — and costly under contention: threads queue, the OS parks and wakes them (microseconds each, versus ~nanoseconds for the increment), and your 16 cores serialize into 1 at the hot spot. A lock converts parallelism into a queue; sometimes that's exactly right, but pay attention to *what* you put inside it.

**Rung 2 — Make it one step: atomic instructions.** CPUs offer single instructions that perform read-modify-write indivisibly across cores — fetch-and-add, and the universal building block **compare-and-swap (CAS)**: "write `new` only if the value is still `expected`; tell me whether you won."

```java
AtomicLong count = new AtomicLong();
count.incrementAndGet();            // lock-free fetch-and-add / CAS loop

// what a CAS retry loop looks like inside:
long cur;
do { cur = count.get(); } while (!count.compareAndSet(cur, cur + 1));
```

No OS involvement, no parking — losers simply *retry*. Under moderate contention this crushes mutexes. Under extreme contention on one variable, retries burn CPU and cache lines ping-pong between cores — which sends you back to Rung 0 (split the counter).

Hold onto CAS. It is **optimistic concurrency in miniature** — "act, then verify nobody interfered, retry if they did" — and Chapter 5 will rebuild the exact same idea with SQL (`UPDATE … WHERE version = ?`), Chapter 14 with batched counters, and DynamoDB-style conditional writes do it across a network.

## The same bug, wearing a database costume

Move the counter into a table and the race comes along:

```sql
-- application code: read, then write. WRONG under concurrency.
SELECT views FROM posts WHERE id = 42;        -- both app servers read 500
UPDATE posts SET views = 501 WHERE id = 42;   -- both write 501
```

Two app servers interleave exactly like two threads. The fixes are the same ladder, in SQL clothing:

- *One step:* `UPDATE posts SET views = views + 1 WHERE id = 42;` — the database performs read-modify-write under its own row lock; atomic from your perspective.
- *Take turns:* `SELECT … FOR UPDATE`, then write, then commit (pessimistic — Chapter 5).
- *Verify-and-retry:* `UPDATE … SET views = 501 WHERE id = 42 AND views = 500` and check rows-affected (optimistic — Chapter 5).
- *Don't share:* at very high rates even the atomic UPDATE melts — every increment is a WAL write and a hot row lock. Then you batch and partition (Chapter 14).

One mental model, four scales: **CPU instruction → mutex → database row → partitioned stream.** The interview question "why is count++ not atomic" is really asking whether you see that continuity.

## Build it yourself

1. Reproduce the loss: two threads, 1M unsynchronized increments each. Then fix it four ways — `synchronized`, `AtomicLong`, `LongAdder`, single-writer queue — and benchmark all four at 1, 4, 16 threads. The crossover points *are* the lesson.
2. Reproduce it against a real database with two concurrent sessions doing read-then-update. Then fix with the relative `UPDATE views = views + 1` and prove correctness under 100 parallel clients.
3. Inspect the machine code of an increment (`javap -c`, or `gcc -S` for C) and find the load/add/store triplet with your own eyes.
4. Stretch: implement a spinlock with CAS, then measure why spinning is terrible when threads > cores.

---

*Incrementing was the toy version. Now the real thing: two people, one seat, money on the line.* [→ Chapter 5](05-the-last-seat-on-the-plane.md)
