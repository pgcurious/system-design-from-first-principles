# 18. Replication and the Read-Your-Own-Writes Problem

> **The question.** A user edits their profile photo, the save succeeds — and the very next page load shows the *old* photo. Nothing is down; nothing errored; support tickets say "your app is haunted". Meanwhile your ops runbook contains the sentence "if the primary dies, promote a replica", and last Tuesday that sentence quietly created *two* primaries. One mechanism underlies both hauntings. Master it.

## Why copy at all

Three reasons, usually all at once: **read scale** (one primary can't serve every read; replicas can), **availability** (machines die; a copy keeps serving), and **durability** (Chapter 11 made one disk honest; fire makes one disk irrelevant). The canonical arrangement is **single-leader**: all writes go to the primary, which appends them to a replication log (its WAL, repurposed — the same log from Chapter 11 now has an audience); replicas subscribe and replay, in order.

The first law of replication: **copies take time.** The only question is who waits.

- **Asynchronous:** primary commits and acks; replicas catch up "soon" (ms… or minutes under load). Fast writes; on primary death, un-replicated tail writes are *gone* — acknowledged, then vanished.
- **Synchronous:** primary waits for replica acks before acking the client. No lost writes; every write pays the slowest replica's latency, and a dead replica can block all writes (availability inverted).
- **Semi-sync / quorum:** wait for *some* — e.g., any 1 of 2 replicas, or a majority. The grown-up setting: bounded loss-risk, bounded latency. (Leaderless quorum systems generalize this: write to W of N copies, read from R, and if `W + R > N` the read set must intersect the write set — someone you read from has the newest value. A famous cloud database uses 6 copies across 3 zones with W=4, R=3: any zone can vanish and writes continue.)

## Replication lag becomes a *user-visible lie*

The photo bug, mechanically: write → primary; next read → load-balanced to a replica still 800 ms behind; user reads the past. The database did nothing wrong — *you* did, by serving a read that violates a promise the UI just made. Three consistency promises are worth knowing by name, in increasing strength:

1. **Read-your-own-writes:** a user always sees their *own* writes. (Others may lag — nobody notices someone else's photo being 1 s stale.)
2. **Monotonic reads:** a user never sees time go *backwards* (refresh shows the new photo, refresh again shows the old — worse than consistently stale, because it reads as insanity).
3. **Strong / linearizable reads:** everyone sees every committed write immediately — i.e., read from the primary (or a quorum); pay for it.

Practical recipes for №1, cheapest first:

- **Sticky-after-write:** after any write, pin that user's reads to the primary for T seconds (cookie or session flag with a timestamp). Simple, slightly crude — T is a guess, and write-heavy users camp on the primary.
- **Causal tokens — the precise fix:** every write returns the primary's log position (LSN/GTID — "this write is event №18,442,031"). The client carries the token; every read goes to *any* replica with the predicate "serve only if you've replayed ≥ №18,442,031" — natively supported in major engines (wait-for-LSN/GTID functions); else wait briefly or fall through to the primary. Lag stops being a lie and becomes a *visible constraint you route around*. Monotonic reads come almost free: remember the highest token you've *seen*, never accept a replica behind it.

> **Analogy.** A government gazette printed in the capital and couriered to district offices. You file a name-change in the capital, then walk into your district office an hour later — they haven't received that gazette edition yet and call you by the old name. The fix isn't faster couriers; it's the *receipt in your hand*: "edition №3,114" — any clerk either has that edition (serves you) or sends you to the capital. And a clerk who's seen №3,114 must never quote №3,113 at you again.

## Failover — where replication earns its reputation

The primary dies. The runbook says: detect, pick the most-caught-up replica, promote it, repoint everyone. Each verb hides a trap:

- **"Detect"** — you cannot distinguish *dead* from *slow* from *unreachable-by-the-monitor-but-fine-for-clients* (the network is not a reliable witness). Timeout-based detection has false positives, period. Hair-trigger detectors cause flappy failovers; this is why detection should require multiple observers agreeing (and why that agreement is consensus — see below).
- **"Promote"** — with async replication, the freshest replica may still lack the primary's final writes: promoting *chooses to lose them*. Quantify it (bytes/seconds of acceptable loss — your real RPO) *before* the incident, in writing.
- **"Repoint"** — the deadly verb. If the old primary was merely partitioned and **still believes it's primary**, two nodes now accept writes: **split-brain**, divergent histories, the only truly unmergeable failure. The old primary must be **fenced** before the new one accepts traffic: cut its power/network (the industry's affectionate term is STONITH — *shoot the other node in the head*), revoke its credentials, or use **epoch numbers** — each promotion increments an era counter, and replicas/storage/clients reject writes stamped with a stale era. Fencing is not optional garnish; it is the difference between failover and data corruption.

Who decides all this without *itself* split-braining? A majority vote among an odd number of observers — which is the door to consensus protocols (Raft, Paxos). We won't derive them here; carry the dependency honestly: **automated failover is consensus or it is roulette.** (Managed databases hide this machinery, not the trade-offs — you still choose sync mode, and your app still handles lag.)

## Trade-offs that matter

| Choice | Buys | Costs |
|---|---|---|
| Async replicas | write latency, cheap read scale | RPO > 0; lag anomalies |
| Sync/quorum | zero/bounded loss | latency; availability coupling |
| Read from replicas freely | throughput | haunted UX (fix with tokens) |
| Aggressive auto-failover | low MTTR | flapping; split-brain risk without fencing |
| Conservative/manual failover | safety | minutes of downtime, 3 AM humans |

## Build it yourself

1. Stand up primary + two replicas (containers). Write a load generator, then `SIGSTOP` one replica's replay to *manufacture* lag; reproduce the stale-photo bug with a load-balanced read.
2. Implement read-your-writes both ways: sticky-after-write, then LSN/GTID tokens (wait-for functions). Verify under induced 5-second lag; then implement monotonic reads with a high-water token in the client.
3. Run a failover drill: kill the primary under write load, promote, repoint. Measure: writes lost (count them — that's your RPO), seconds of unavailability (RTO). Now repeat *without* killing — just partition the old primary — and demonstrate split-brain in a toy setup; then add epoch fencing and demonstrate its absence.
4. Configure semi-sync; measure p99 write latency vs async, and writes-lost-on-kill vs async. Two numbers, one trade, now *yours* instead of folklore's.

---

*Replication copies one shard's history. The last hard promise: a transaction that must change* two *shards — both or neither — when either machine can die mid-sentence.* [→ Chapter 19](19-two-phase-commit.md)
