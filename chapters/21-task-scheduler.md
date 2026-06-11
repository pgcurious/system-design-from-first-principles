# 21. A Fault-Tolerant Task Scheduler

> **The question.** Tenants define jobs: "send my report at 02:00 daily", "retry this webhook in 5 minutes", "rebuild the index every Sunday". You'll have 50 million scheduled executions a day across thousands of machines. Cron on one box dies with the box; cron on *every* box runs everything N times. Design the thing in between: nothing fires late (beyond an SLA), nothing fires twice (beyond a documented blip), and the death of any worker is a non-event.

## Reframe: a scheduler is a database queue with a clock

Strip the problem: there is a set of *future obligations*; something must notice when each comes due and hand it to a worker exactly once-ish. That's Chapter 20's queue where visibility is governed by *scheduled time* — plus a recurrence rule that re-inserts the next occurrence. Resist the exotic; the boring relational design is the industrial one:

```sql
CREATE TABLE jobs (
  id            BIGINT PRIMARY KEY,         -- Chapter 16's IDs
  spec          JSONB,                      -- what to run (see "describing work")
  schedule      TEXT,                       -- cron expr, or NULL for one-shot
  next_fire_at  TIMESTAMPTZ NOT NULL,
  status        TEXT DEFAULT 'scheduled',   -- scheduled|leased|done|failed|dead
  lease_until   TIMESTAMPTZ,
  attempts      INT DEFAULT 0
);
CREATE INDEX idx_due ON jobs (next_fire_at) WHERE status = 'scheduled';
```

That partial index on `next_fire_at` is the entire data-structure insight: "what's due?" is a **range scan on a B+ tree** (Chapter 7) — `WHERE next_fire_at <= now() ORDER BY next_fire_at LIMIT 100` reads exactly the leftmost leaf entries and nothing else. A timer wheel or priority heap in memory does the same job faster but forgets on crash; the database version *is* the WAL'd, replicated one (Chapters 11, 18). Start there; cache in RAM only when measurement demands it.

## The poller fleet — leases, again

Run **N identical pollers**, each looping:

```sql
WITH due AS (
  SELECT id FROM jobs
   WHERE status = 'scheduled' AND next_fire_at <= now()
   ORDER BY next_fire_at
   LIMIT 100
   FOR UPDATE SKIP LOCKED                  -- N pollers, zero convoy (Ch. 20)
)
UPDATE jobs j SET status='leased', lease_until = now() + interval '5 minutes',
                  attempts = attempts + 1
  FROM due WHERE j.id = due.id
RETURNING j.id, j.spec;
```

then dispatching each claim to an executor. Fault tolerance falls out of three familiar pieces, now combined:

- **Worker dies mid-job** → it stops heartbeating (`UPDATE lease_until = now()+5min` every minute); the lease expires; a reaper flips `leased`-and-expired back to `scheduled`; another poller claims it. Death is a delay, not a loss.
- **Poller dies** → it held nothing exclusive; the fleet's remaining members simply claim what it would have. Adding pollers = capacity; removing = nothing. (This *is* "rebalancing" — stateless competition over a shared table needs no assignment protocol. Schedulers that pre-assign jobs to workers reintroduce one — consistent hashing, Chapter 17 — and must then handle reassignment-on-death explicitly. Competition is the simpler default; assignment buys cache locality when executions are huge.)
- **Duplicate fire risk** → at-least-once is the floor (lease expiry can resurrect a job whose worker finished but couldn't ack — Chapter 20's contract). So executions carry an **idempotency key** `(job_id, fire_time)`: the report-sender checks/inserts it before sending. Documented blip, bounded to nil by consumer discipline.

Recurrence: on successful completion, compute the next occurrence from the cron spec and `UPDATE next_fire_at, status='scheduled'` — the job re-enters the future. One subtle policy decision hides here, the **misfire policy**: the fleet was down 02:00–02:40; the 02:00 job is 40 minutes late — run it now? skip to tomorrow? run *all* missed occurrences (a backfill stampede)? There is no universal answer — "send report" wants run-once-now; "increment billing cycle" wants every missed occurrence; "refresh cache" wants skip. Make it a per-job declared field, never an accident of implementation.

## Clocks, herds, and the :00 problem

Two time-truths to respect:

- **Wall clocks lie** (Chapter 16's scars, Chapter 18's lag): pollers' clocks skew; rely on *the database's* `now()` in claims so there's one arbiter of "due". DST makes "02:30 daily" fire twice or never in certain timezones — store schedules in UTC or use timezone-aware cron libraries, and test the two cursed nights of the year.
- **Humans love round numbers:** a third of all jobs say "at :00". Your load graph is a flatline with a skyscraper every hour — capacity must be provisioned for the skyscraper. Defenses: **jitter** offered at registration ("02:00 ± 5 min" unless exactness matters — most tenants accept), flatten internally by spreading `next_fire_at` within a tolerance window, and rate-limit dispatch per downstream so 40,000 simultaneous webhooks don't become your outage *and* theirs (Chapter 14's herd, scheduled in advance).

> **Analogy.** A railway station master's slate. Every departure is chalked in time order (the index); any free guard takes the topmost due train and *signs it out for 10 minutes* (lease). A guard who collapses simply stops renewing the signature — the slate offers the train to the next guard. No train belongs to any guard; the slate, not the guards, is the institution. And when every train is scheduled for 5 o'clock sharp, the platform — not the slate — is what fails.

## Describing and running arbitrary work

A multi-tenant scheduler must not `eval()` tenant code in its own process. The spec should be **declarative data**, with executors per type:

```json
{ "type": "http_webhook", "url": "…", "timeout_s": 30, "retry": {"max": 5, "backoff": "exp+jitter"} }
{ "type": "container",    "image": "tenant/report:v3", "cpu": 1, "mem_mb": 512 }
```

HTTP-callback executors cover most SaaS cases at trivial cost; container executors handle "run my code" with real isolation at real cost (image pulls, scheduling latency — overkill for a 200 ms task; right for a 20-minute build). Per-execution accounting (start/end, exit status, output pointer) turns the scheduler into its own audit log — and **SLA observability** is non-optional: emit `fire_latency = started_at − next_fire_at` per execution; alert on the p99, because a degrading scheduler fails *silently* — nothing errors, everything is merely late.

The scale-out story when one `jobs` table saturates is the book folding back on itself: shard by `hash(job_id)` (Chapter 15) with pollers per shard, or partition the timeline (Chapter 20's log) — at which point you've built, from spare parts you now own, the architecture inside every managed cron service.

## Build it yourself

1. Build the minimal scheduler: table + 3 pollers + lease + reaper, executing `http_webhook` jobs against a dummy endpoint. Schedule 10k one-shots in a burst; measure fire-latency p50/p99.
2. Run the chaos drill: kill a worker mid-execution and a poller mid-claim, every few seconds, for an hour, under load. Assert: zero lost executions, duplicates only at lease boundaries, all caught by the idempotency key.
3. Implement cron recurrence + all three misfire policies; stop the fleet 45 minutes; verify each policy does exactly what its name says.
4. Schedule 5,000 jobs at exactly :00 with and without jitter/flattening; graph dispatch QPS and downstream p99. Compute your scheduler's "unit economics": executions/sec per poller, DB QPS per 1k jobs — the numbers that tell you when to shard.

---

*From clocks back to humans: the next part builds the indexes behind the search box — starting with the structure that reads a billion documents so you don't have to.* [→ Chapter 22](22-inverted-index.md)
