# 3. Pushing, Not Polling — Real-Time Updates from a Server That Can't Call You

> **The question.** You're building a deployment dashboard. A user clicks "Deploy", the build takes 4 minutes, and they want to watch status and logs live. The server cannot open a connection *to* the browser. Design the update channel — four different ways — and know exactly when each one is the right answer.

## The asymmetry that creates the whole problem

HTTP's model: client speaks, server replies, conversation over. The server can't initiate — browsers don't run listening sockets, and the user's device is behind NAT and firewalls that drop unsolicited inbound packets. So "the server pushes" must somehow be built *on top of* connections the client opens. Every real-time technique is a different answer to one question: **who holds the connection open, and for how long?**

## Option 1 — Short polling: "Are we there yet?"

Client asks every N seconds: `GET /deployments/42/status`.

```
loop: sleep(3s); status = GET /status; render(status)
```

- **Cost:** QPS = clients ÷ interval, *regardless of whether anything changed*. 10,000 dashboards polling every 3 s = 3,333 req/s of mostly "no change". Each request repays the full HTTP overhead tax.
- **Staleness:** up to N seconds, average N/2.
- **Virtue:** brutally simple. Stateless. Survives proxies, load balancers, serverless platforms, and intern code. Failure recovery is automatic — the next poll is a fresh start.

Shrink N for freshness and the cost explodes; grow it and the product feels dead. The dial has no good setting — which tells us the *model* is wrong, not the parameter. Polling spends requests proportional to *time*, but information arrives proportional to *events*.

## Option 2 — Long polling: the held question

Same request — but if nothing changed, the server **doesn't answer**. It parks the request (cheaply, on an event loop, not a blocked thread) until an event arrives or a ~30 s timeout fires; the client immediately re-asks.

Now cost is proportional to *events* (plus a heartbeat-rate of timeouts), and latency is near-zero. We've inverted polling without changing the protocol — which is why long polling still matters: it works through *anything* that speaks plain HTTP. Old corporate proxies, strict gateways, every SDK ever written.

The fine print you must get right:

- **The gap.** Between receiving an answer and re-asking, events can occur. The client must send a cursor ("I've seen up to event 17") so the server replays anything missed. Without this, long polling silently drops updates.
- **Server-side parking** must be event-driven. One blocked thread per waiter resurrects the connection-cost problem of Chapter 2 at 10,000 waiters.

> **Analogy.** Short polling is phoning the tailor every hour: "Ready?" Long polling is the tailor saying "stay on the line; I'll speak when it's done" — and if the line drops at the hour mark, you immediately call back and quote your token number.

## Option 3 — Server-Sent Events: a response that never ends

Why re-ask at all? **SSE** is one `GET` whose response body simply… never finishes. Content-type `text/event-stream`; the server writes a small text frame per event:

```
id: 18
event: log
data: {"line":"Pushing image 4/7…"}

```

The browser's `EventSource` API gives you the two hard parts *free*: **auto-reconnect**, and on reconnect it sends `Last-Event-ID: 18` — the cursor problem from long polling, solved in the protocol itself.

Limits, by construction: **one-way** (server→client; the client still POSTs normally — fine for dashboards), text-only, and it's an open connection per viewer, so your front door (nginx, LB idle timeouts, per-server FD limits) must be configured for many long-lived, mostly-idle connections.

## Option 4 — WebSockets: a socket, negotiated politely

When the client also streams *to* the server at high frequency — chat, multiplayer, collaborative editing, trading — request/response itself is the wrong shape. A WebSocket starts life as an HTTP request with `Upgrade: websocket`; after the `101` response, the connection stops being HTTP and becomes a **full-duplex message stream**, both directions, binary or text, minimal framing.

The price is that you've left HTTP's ecosystem. Everything HTTP gave you, you now own:

- **Reconnection and replay** — yours to build (heartbeats to detect dead peers, client backoff, server-side buffers or a broker to replay missed messages).
- **State** — a WebSocket welds a user to a server, breaking the statelessness that made scaling trivial (Chapter 1). Broadcasting to users spread across 20 servers now requires a backplane — typically Redis pub/sub or Kafka connecting the server fleet (Chapter 20).
- **Deploys** — restarting a server severs 50,000 conversations at once. Drain gracefully; expect reconnection stampedes and add **jitter** (a herd of synchronized retries is a self-inflicted DDoS — Chapter 14 meets this again).

## Choosing, from the traffic's shape

| | Direction | Latency | Infra friendliness | State on server | Right when |
|---|---|---|---|---|---|
| Short poll | C→S | ~N/2 | Perfect | None | Change is slow; simplicity wins |
| Long poll | C→S held | ~0 | Excellent | Parked request | Push needed through hostile middleboxes |
| SSE | S→C stream | ~0 | Good (plain HTTP) | Open conn | Live feeds, dashboards, notifications |
| WebSocket | Both | ~0 | Needs care end-to-end | Open conn + session | Chat-like, bidirectional, high-frequency |

A sound default: **SSE for server→client, plain HTTP for client→server; WebSockets only when the client truly streams.** And the deploy dashboard? Status by SSE; logs by SSE; the "Deploy" click is one boring POST. If the platform only allows request/response — long poll. If it's an internal tool checked twice a day — short poll and go home early.

## Build it yourself

1. Mock a slow operation (a fake "provision server" call that sleeps 60 s, progressing through states). Expose `GET /status` and write a short-polling client. Measure requests consumed per completed operation.
2. Convert it to long polling (park until state changes or 25 s). Add the event-cursor and prove, with a test that fires two rapid state changes, that nothing is lost in the gap.
3. Re-implement as SSE; kill the server mid-stream and watch `Last-Event-ID` replay work. Then put nginx in front and discover which buffering/timeout settings break streaming (`proxy_buffering off`…).
4. Build the log streamer over WebSockets with a two-server fleet and Redis pub/sub as backplane; kill one server and make the client reconnect to the other without losing a log line. That last clause is where all the learning lives.

---

*We've moved bytes to and from the server politely. Now we go inside, where two requests arrive at the same instant and try to update the same number.* [→ Chapter 4](04-why-count-plus-plus-is-not-atomic.md)
