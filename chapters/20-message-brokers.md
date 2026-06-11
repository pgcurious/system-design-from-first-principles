# 20. Message Brokers from Scratch — Queues vs Logs

> **The question.** Order placement must trigger: payment capture, inventory decrement, an email, a fraud check, and analytics. Calling five services synchronously couples your checkout latency — and availability (Chapter 19's arithmetic) — to all five. You decide to "put a queue in the middle." But *which* middle? Build both kinds of broker on a plain SQL database, and the differences will stop being vendor trivia and become physics.

## What a broker actually sells

Decoupling, in three dimensions: **time** (consumer may be down now; the message waits), **rate** (producer bursts at 10k/s; consumer drains at 2k/s; the buffer absorbs — back-pressure made tangible), and **knowledge** (producer doesn't know who consumes; new consumers appear without touching the producer). The checkout writes one event and returns; five downstream systems proceed at their own pace.

Beneath every brand name, exactly two data models exist — and they answer one question differently: **what happens to a message when it's consumed?**

## Model 1 — The queue: messages are *work*

A queue distributes **tasks**, each to be done **once** by *whichever* worker grabs it first. Consumption destroys: claim → process → delete. Competing consumers = horizontal scaling of work.

Build it on SQL (the exercise that teaches everything):

```sql
CREATE TABLE queue (
  id BIGSERIAL PRIMARY KEY,
  payload JSONB,
  visible_at TIMESTAMPTZ DEFAULT now(),   -- the lease clock
  attempts INT DEFAULT 0
);

-- claim (the entire art is in this statement):
WITH c AS (
  SELECT id FROM queue
   WHERE visible_at <= now()
   ORDER BY id
   LIMIT 1
   FOR UPDATE SKIP LOCKED                  -- ← the magic
)
UPDATE queue q
   SET visible_at = now() + interval '30 seconds',   -- invisibility lease
       attempts   = attempts + 1
  FROM c WHERE q.id = c.id
RETURNING q.id, q.payload;

-- ack = DELETE; the lease expiring = automatic retry
```

Every clause is a lesson:

- **`FOR UPDATE SKIP LOCKED`** — without it, 50 workers all queue on the same first row (Chapter 5's lock convoy: your "scalable" queue serializes). *Skip locked rows* means each worker claims a *different* row, contention-free. (Before databases offered it, this was done with racy `UPDATE … WHERE claimed_by IS NULL` dances.)
- **`visible_at` lease, not a `claimed` flag** — a worker that dies mid-job must not orphan the message. The lease *expires by itself*; the message reappears; another worker retries. Crash-safety via timeout, no janitor needed (the same lease idea as Chapter 5's seat holds and Chapter 21's job claims).
- **`attempts`** — a message that fails repeatedly is *poison* (malformed payload, bug, or downstream permanently angry). After N attempts, move it to a **dead-letter queue** — quarantine with full forensics — instead of retrying forever and clogging the workers. Every serious queue deployment has a DLQ and an alarm on it.

The lease mechanism dictates the delivery contract: **at-least-once** (worker finishes the job but dies before DELETE → lease expires → redone). Exactly-once *delivery* is not on the menu — the realistic target is exactly-once *effect*: **idempotent consumers** (an `INSERT … ON CONFLICT DO NOTHING` keyed by message-id; a processed-ids table; a natural idempotent operation). Write every consumer assuming redelivery; this single habit prevents a career of duplicate-email incidents. (At-most-once — delete on claim, lose on crash — is occasionally right for fire-and-forget telemetry; choose it explicitly or not at all.)

## Model 2 — The log: messages are *facts*

The fraud team wants every order event; so does analytics; so will a service that doesn't exist yet. Work-queues are wrong here — a fact consumed by one team would vanish for the others. Invert the design: **the broker stores an immutable, append-only sequence; consumers carry their own bookmarks.**

```sql
CREATE TABLE log (
  partition INT,
  offset    BIGINT,        -- dense per-partition sequence
  payload   JSONB,
  PRIMARY KEY (partition, offset)
);
CREATE TABLE bookmarks (
  consumer_group TEXT, partition INT, next_offset BIGINT,
  PRIMARY KEY (consumer_group, partition)
);
-- consume = SELECT … WHERE offset >= next_offset ORDER BY offset LIMIT 100
-- ack     = UPDATE bookmarks SET next_offset = …   (the consumer's own state!)
```

Consumption no longer mutates the data at all — reading is cheap fan-out: a thousand consumer groups cost the broker almost nothing (this is the Kafka model). What you gain is profound: **replay** (deploy a fixed fraud model, rewind `next_offset`, recompute history — Chapter 14 used exactly this), **late subscribers** (new service reads from offset 0), **ordering** per partition (offsets are a total order within a partition; Chapter 14's single-writer-per-key trick rides on `partition = hash(key)`). What you pay: retention is by *time/size policy* (the log grows; you trim by age — facts expire, work doesn't), and **parallelism is quantized by partition count** — one partition = one ordered stream = at most one active consumer per group; choose partition counts with growth in mind.

> **Analogy.** A queue is the tiffin-carrier rack at a lunch delivery hub: each dabba is *taken* by exactly one runner, and an unclaimed dabba past its time is re-dispatched (lease). A log is the town notice board: notices are *posted*, never taken; every reader keeps their own "read up to here" mark in their head; a newcomer reads the whole board; old notices come down after a month (retention).

## Choosing — and the integration that makes both honest

| Question | Queue (SQS-shaped) | Log (Kafka-shaped) |
|---|---|---|
| Message is… | a task, done once | a fact, witnessed by many |
| After consumption | deleted | retained until policy expiry |
| Fan-out | competing workers split it | each group gets everything |
| Ordering | usually best-effort | strict per partition |
| Replay | impossible (it's gone) | the headline feature |
| Scale unit | workers | partitions |
| Failure tool | lease + DLQ | bookmark rewind |

Checkout, settled: order events → **log** (facts: fraud, analytics, future consumers, replay); email dispatch and other one-shot side-effects → **queue** workers fed *from* the log. And the producer-side gap — "commit the order in Postgres *and* publish the event, atomically" — is Chapter 19's outbox pattern: business row + outbox row in one local transaction, a relay tails the outbox into the broker, consumers stay idempotent. Database-and-broker glued without a single vote.

## Build it yourself

1. Build the SQL queue exactly as above. Load-test 50 concurrent workers with and without `SKIP LOCKED`; graph claims/sec. The convoy collapse without it is the best argument you'll ever see for reading lock semantics.
2. Kill workers mid-job; verify lease-expiry redelivery; then write a deliberately duplicate-sensitive consumer (sends "email"), watch it double-send under crash-retry, and fix it with an idempotency table. Add `attempts` + DLQ at 5.
3. Build the SQL log: partitioned append, per-group bookmarks, two consumer groups at different speeds over the same events. Implement replay by resetting a bookmark. Then partition by `hash(order_id)` and prove per-order ordering survives 8 partitions × 8 consumers.
4. Benchmark both on your machine: max sustained msgs/sec, p99 end-to-end latency at 4×, 16×, 64× consumers. Find where the database backend taps out — *that* number is why purpose-built brokers exist, and now you know exactly what they optimize.

---

*Brokers move work triggered by events. One trigger remains unserved: the clock itself — "run this at 2 AM, retry if it fails, and never run it twice."* [→ Chapter 21](21-task-scheduler.md)
