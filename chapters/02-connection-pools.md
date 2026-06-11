# 2. Why Every Backend Has a Connection Pool

> **The question.** Your API server handles 2,000 requests/second, and each needs the database. A teammate proposes: "Open a connection per request, close it after. Simple, stateless, clean." Production melts within minutes. Derive exactly why — and exactly how big the pool that fixes it should be.

## What a "connection" actually costs

A database connection is not a value; it's a *relationship* with state on both ends.

**To create one:** a TCP handshake (1 RTT — Chapter 1), a TLS handshake (1 RTT), then database authentication and session setup (another round trip or more, plus password hashing work on the server). Easily 5–50 ms and real CPU *before any query runs*.

**To hold one:** the expensive end is the server's. Classic PostgreSQL dedicates a **process** per connection; MySQL a thread. Each carries megabytes of buffers, catalog caches, and scheduler weight. A database that's perfectly happy executing 5,000 queries/second can be *destroyed* by 5,000 open connections, because 5,000 runnable processes thrash the CPU scheduler and memory long before the query engine is the bottleneck.

So at 2,000 req/s, connection-per-request means 2,000 handshakes/second of pure overhead *and* a connection count that tracks your concurrency spikes — the database dies of context switching during exactly the traffic spike you needed it most.

Two derived rules:

1. **Reuse** connections — pay setup once, amortize over thousands of queries.
2. **Bound** them — the database has a sweet spot of concurrent work; protect it *from your own app*.

A reusable, bounded set of expensive objects is a **pool**. Note the second rule is the subtle one: a pool is not primarily a performance optimization, it's a **back-pressure valve**. When the system is overloaded, requests queue *at the pool* (cheap: a waiting thread) instead of *inside the database* (expensive: a thrashing server). Overload converts to latency instead of collapse.

> **Analogy.** A chai stall with 12 glasses. Glasses are washed and reused, not manufactured per customer. When 30 customers arrive, 18 wait at the counter — the stall itself never has 30 half-poured glasses in flight. The queue forms *outside* the bottleneck, which keeps the bottleneck efficient.

## The mechanism: a bounded blocking queue

Strip every pool library to its skeleton and you find one data structure:

```java
public final class ConnectionPool {
    private final BlockingQueue<Connection> idle;

    public ConnectionPool(int size, ConnectionFactory factory) {
        this.idle = new ArrayBlockingQueue<>(size);
        for (int i = 0; i < size; i++) idle.add(factory.create()); // eager warm-up
    }

    public Connection borrow(Duration timeout) throws TimeoutException {
        Connection c = idle.poll(timeout.toMillis(), MILLISECONDS);
        if (c == null) throw new TimeoutException("pool exhausted");  // back-pressure, made visible
        return c;
    }

    public void release(Connection c) {
        if (!c.isHealthy()) { c.closeQuietly(); idle.add(factory.create()); return; }
        idle.add(c);
    }
}
```

`ArrayBlockingQueue` gives us, for free, the three properties we derived: **bounded** (capacity), **blocking** (callers wait when empty — that's the back-pressure), and **thread-safe handoff**. Everything else in a production pool (HikariCP, etc.) is hardening around this skeleton:

- **Borrow timeout** — a request that can't get a connection in 500 ms should fail fast, not pile up forever. Unbounded waiting converts overload into an outage; a timeout converts it into a measurable error rate.
- **Health validation** — connections die silently (DB restarts, firewalls drop idle TCP flows). Validate on borrow, or run a keepalive.
- **Leak detection** — a borrowed-but-never-returned connection is gone forever from a fixed pool. Track checkout age; scream past a threshold. (This is why `try (Connection c = …)` / `finally` discipline matters more than any tuning.)
- **Max lifetime** — recycle connections every ~30 min so the fleet rolls gracefully through DB failovers and load balancer changes.

## Sizing: Little's Law, not vibes

How many connections? **Little's Law**: the average number of items in a system equals arrival rate × time each item spends inside.

```
connections needed = QPS × mean time a connection is held
```

2,000 queries/s × 5 ms average hold = **10 busy connections**. Engineers guess 200; arithmetic says ~10–20. Oversizing isn't just waste — it *reduces* database throughput, because beyond roughly the database's effective parallelism (≈ cores, adjusted for I/O wait), extra concurrent queries only add scheduler contention. A famous production observation: dropping a pool from hundreds to a few dozen *increased* throughput. The pool size is the database's concurrency budget, and it should be small.

Two corollaries people miss:

- The hold time in the formula includes *your* code's time between borrow and release — fetch a connection, then call a slow external API while holding it, and your pool "mysteriously" exhausts. Borrow late, release early.
- With 50 app instances × pool of 20, the database sees up to 1,000 connections. **Pool math is fleet-wide.** This is why server-side poolers (PgBouncer, ProxySQL) exist: they multiplex thousands of app-side connections onto a few dozen real DB sessions, re-applying the same idea one layer down.

## Trade-offs that matter

| Choice | Buys you | Costs you |
|---|---|---|
| Small pool | DB protected, best throughput | Queueing latency at spikes |
| Large pool | Absorbs bursts of *short* queries | Context-switch thrash, hidden overload |
| Borrow timeout short | Fast failure, clear signal | Errors during recoverable blips |
| Validation on every borrow | No dead-connection errors | +1 round trip per borrow (use cheap checks) |

## Build it yourself

1. Implement the pool above. Add borrow timeout, a `validate()` on borrow, and leak detection (log stacks of connections held > 10 s).
2. Load-test against a local MySQL/Postgres: connection-per-request vs pool of 10 vs pool of 200, at 1k req/s. Plot p99 latency and DB CPU. Find the knee.
3. Compute your pool size from Little's Law using real numbers from any service you run, then validate by experiment.
4. Stretch: make the pool *elastic* (min/max, idle eviction) and observe what elasticity does to p99 during a cold burst.

---

*A pool handles many requests over one connection. The opposite problem also exists: one logical "request" that never ends — a client that wants updates forever.* [→ Chapter 3](03-pushing-not-polling.md)
