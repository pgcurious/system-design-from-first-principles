# 19. Two-Phase Commit — Atomicity Across Machines, at a Price

> **The question.** A wallet transfer: debit ₹500 from Asha's account on shard 3, credit it to Vikram's on shard 9 (Chapter 15 put them on different machines). Both must happen, or neither — partial execution mints or destroys money. Each shard is individually ACID; the network between them eats messages; either machine can die mid-step. Build atomicity across the gap — then understand why architects spend careers *avoiding* what you built.

## Why the obvious thing fails

```
commit on shard 3   ✓
commit on shard 9   ✗  (crash / timeout / constraint)
```

Shard 3's commit is *final* — that's what commit means (Chapter 11's fsync promise). You cannot un-commit it; "compensate later" means a window where money is missing and a compensation that can itself fail. Sequential commits aren't atomic; they're two hopes in a trench coat.

The root problem: each participant decides *unilaterally and irrevocably*. Atomicity across machines requires **separating the promise from the act** — first collect promises from everyone, and only then tell anyone to act.

## The protocol, derived

Add a **coordinator** running two phases:

**Phase 1 — Prepare (the vote).** Coordinator sends each participant the work. Each participant does *everything short of commit*: executes, acquires locks, **writes the changes and the vote to its WAL and fsyncs** — then replies YES or NO. A YES is a contract: *"I can now commit even if I crash and restart"* — that's why the fsync (Chapter 11) is non-negotiable; a YES held only in RAM is a lie waiting for a power cut.

**Phase 2 — Commit (the decision).** All YES → coordinator **logs COMMIT to its own WAL** (this fsync *is* the moment of atomic truth — a single durable bit on one machine, the whole trick of the protocol: the multi-machine question collapsed to one local write), then tells everyone to commit. Any NO, or any timeout → logs ABORT, tells everyone to roll back. Participants ack; done.

Crash anywhere and recovery reads logs: a participant that never voted YES can abort freely; a participant that voted YES must ask the coordinator what was decided; the coordinator's log holds the verdict. Every failure has a defined answer — except one.

## The flaw that defines the protocol

A participant has voted YES. The coordinator goes silent — crashed before (or while) broadcasting the verdict. The participant now sits **in doubt**:

- It cannot commit — maybe another participant voted NO.
- It cannot abort — maybe the verdict was COMMIT and others have already applied it.
- It cannot decide by timeout — *either* guess risks divergence, the one unforgivable outcome.

So it **blocks**: holding locks (Chapter 5) on the affected rows — wallet rows frozen, lock queues forming behind them, timeouts cascading outward — until the coordinator returns. 2PC converts coordinator failure into *participant unavailability*. The window is small in the happy case (coordinator recovers, reads log, re-broadcasts), but it is structural: **2PC is a blocking protocol**, and no timeout tuning removes the in-doubt state. (Participants can ask *each other* — if any peer saw the verdict, or any peer hasn't voted, the answer is derivable; if all peers voted YES and none saw a verdict, the doubt stands.) Making the *coordinator itself* a replicated, consensus-backed service (Raft-replicated verdict log) is the modern fix — that's the design inside Spanner-class systems: 2PC for the cross-shard contract, consensus so no single box's death leaves doubt.

> **Analogy.** A wedding. The officiant asks each side: "do you?" — "I do" (prepare: a binding public promise, not yet a marriage). Only after *both* I-do's does the officiant pronounce — the pronouncement is the commit, and it happens at one mouth, at one instant. Now imagine the officiant faints after the I-do's, before pronouncing. Neither party is free to leave (they promised), neither is married (no pronouncement). They stand at the altar — locks held — until the officiant wakes. Nobody may "just decide" — the other side might have heard a pronouncement through the door.

## The bill, itemized

- **Latency:** two sequential round-trips + **two fsyncs on the slowest participant** + one on the coordinator, *per transaction*. The transaction runs at the speed of its slowest member.
- **Throughput:** locks held across the *entire* protocol — multiples of a local transaction's hold time → Chapter 5's contention math worsens by the same multiple on every hot row.
- **Availability arithmetic inverts:** a local transaction needs 1 machine up; a 2-shard 2PC needs 3 (both shards + coordinator). More participants = more nines *required*, not provided. Atomicity coupling is availability coupling.
- **Operational drag:** in-doubt transactions are a pager category of their own (the heuristic-resolution commands in XA tooling exist because 3 AM humans sometimes must guess — the very thing the protocol exists to prevent).

## What architects do instead

The mature reaction to 2PC's bill isn't a cleverer protocol — it's **redesigning so the question doesn't arise**:

1. **Don't split the atom.** Choose shard keys so invariant-bound data co-resides (Chapter 15: both wallets of a *transfer pair* rarely co-reside, but account+ledger+balance for *one* user can). One shard → local ACID → done.
2. **Sagas — trade isolation for availability.** Decompose into local transactions with an *outcome event* after each: debit Asha (committed, immediately visible) → emit `debited` → credit Vikram; on failure, run an explicit **compensation** (refund Asha). No global locks, no in-doubt state — but the intermediate state is *real and observable* (money in flight), compensations must be designed and tested like product features (refunds, apology emails, reversal entries), and every step needs idempotency (Chapter 20's delivery semantics). Sagas are not "2PC lite"; they are a different promise: *eventual* atomicity with visible intermediate states.
3. **Make one side idempotent and retry forever.** Many "distributed transactions" are really "commit locally + guarantee a downstream effect" — solved by the **outbox pattern**: write the business change *and* an outbox row in one local transaction; a relay publishes outbox rows to the broker with at-least-once + consumer idempotency. Atomicity achieved with zero cross-machine voting. This quietly covers most real cases that get misdiagnosed as needing 2PC/XA.

Use real 2PC when the invariant is *truly* simultaneous, the participant count is small and fixed, and the latency bill is payable — or when you're standing on infrastructure (Spanner-class) that industrialized it for you.

## Build it yourself

1. Implement 2PC over two local databases: coordinator with a WAL, prepare/commit RPCs, participant logs. Kill each party at each step (a fault-injection matrix); verify recovery converges to one verdict, never two.
2. Demonstrate the blocking flaw: kill the coordinator post-votes; *measure* lock queue length and p99 on the frozen rows as background traffic piles up behind the in-doubt transaction.
3. Rebuild the same transfer as a saga with an outbox + compensation. Inject the same failures; observe: no blocking, but write the test that *catches the visible intermediate state* — then decide which poison your product prefers. That decision, made consciously, is the chapter.
4. Stretch: replicate the coordinator's verdict log across 3 nodes with majority ack; show coordinator-death no longer blocks participants. You've just re-derived why consensus sits under modern distributed databases.

---

*We've now bent over backwards to make machines agree synchronously. The healthier default for most coupling: don't agree now —* hand off a message *and agree eventually.* [→ Chapter 20](20-message-brokers.md)
