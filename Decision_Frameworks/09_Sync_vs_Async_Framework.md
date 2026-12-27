# SYNC VS ASYNC FRAMEWORK

Version: 1.0
Status: Official
Phase: 5 — Decision Frameworks
Authority: Mandatory

---

# Purpose

Choose between synchronous request/response and asynchronous messaging per interaction — from consistency needs, latency tolerance, and failure reality.

---

# 1. Definitions

- **Synchronous** — caller waits for the result; response path required (HTTP/RPC/gRPC).
- **Asynchronous** — caller emits a message/event and continues; result arrives via callback, polling, or is irrelevant (queue/bus/webhook).

Neither is "more modern." The choice is per interaction, not per system — most real systems are both.

---

# 2. Decision Questions

For each interaction, answer:

1. **Does the user need the answer now?** Waiting at a UI → synchronous by default.
2. **Is the result a receipt or a full computation?** "We received your order" (receipt) can be async; "here is your account balance" cannot.
3. **Can the operation tolerate delay?** Email, reports, exports, webhooks → minutes acceptable → async.
4. **Must it survive the caller's disconnection?** If the client dies mid-request and work must still complete → async.
5. **Consistency requirement** — does the caller need to know the write committed before proceeding (payments, inventory reservation) → sync or sync-wait-on-async.
6. **Fan-out** — one event, many consumers → async naturally.
7. **Rate reality** — will bursts exceed what the downstream can handle synchronously? → async as buffer.

---

# 3. Screening Table

| Characteristic | Prefer sync | Prefer async |
|---|---|---|
| User waits for result | ✓ | |
| Sub-second response required | ✓ | |
| Multi-step long-running process | | ✓ |
| Work must survive caller failure | | ✓ |
| One event → many consumers | | ✓ |
| Bursty load needs smoothing | | ✓ |
| Immediate consistency critical | ✓ | |
| Third-party integration (webhooks) | | ✓ |
| Costly computation (AI, media) | | ✓ |

---

# 4. Hybrid Pattern (Most Common Answer)

Async for the work, sync for the acknowledgment:

```
Client → POST /orders → validates, persists, enqueues → returns202 + operation ID
Worker → consumes → processes → updates status → emits event
Client → polls GET /operations/{id} or receives websocket/push update
```

Components: idempotency key (client retries safely), operation status resource, webhook/callback option, timeout and terminal-state semantics.

This gives responsiveness AND durability — the pattern behind most modern APIs.

---

# 5. Failure Mode Comparison

| Failure | Sync behavior | Async behavior |
|---|---|---|
| Downstream down | Immediate error to caller; caller retries (may duplicate if not idempotent) | Messages queue; processed on recovery (if durable) |
| Slow downstream | Caller threads blocked; cascading timeouts | Backlog grows; lag alert; scale consumers |
| Caller disconnects | Work may be lost mid-flight | Work continues if enqueued first |
| Partial failure in chain | Hard to undo completed steps | Sagas/compensating actions per step |
| Debugging | Straightforward stack | Requires correlation IDs and trace stitching |

Rule: async REQUIRES correlation IDs, dead-letter handling, idempotent consumers, and lag monitoring. Async without these is just distributed spaghetti.

---

# 6. Consistency Handling for Async

- Eventual consistency is a product decision — communicate it in UX ("processing…" states).
- Where strong consistency is mandatory (money, inventory): use sync confirmation or transactional outbox — never "fire event and hope."
- Read-your-own-writes: route the read after write to the source of truth, or accept and design the UX.

---

# 7. Decision Rules

- User waits → sync (or hybrid4).
- No human in the loop + durability matters → async with the full discipline (Section5).
- External webhook delivery → async with signed payloads, retries with backoff, and a delivery log.
- Between microservices: prefer async for events, sync for queries that need immediate answers — and never synchronous chains longer than2 hops in a hot path.
- If unsure: build the sync path first for correctness; extract to async when measurements show latency or reliability pain — with idempotency designed in FROM DAY ONE (retrofitting idempotency is painful).

---

# 8. ADR Contents

- The interaction being decided + answers to Section2
- Failure mode table for the chosen path
- Idempotency and retry design
- Consistency expectations (what users see during delay)
- Monitoring: what proves it's healthy (lag, error rate, correlation coverage)

---

# 9. Verification

- Sync: timeout budgets enforced (no unbounded waits); retry-safe (idempotency proven by test).
- Async: kill the consumer → backlog builds → alert fires → recovery processes all with no duplicates (tested).
- Correlation: one request traceable across all components (sample in production).
- UX: async operations expose honest status; no fake "success" before commit.

---

END OF DOCUMENT
