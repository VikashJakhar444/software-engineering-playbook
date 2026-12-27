# EVENT-DRIVEN PATTERNS

Version: 1.0
Status: Official
Phase: 9 — Patterns Library
Authority: Mandatory

---

# Purpose

Patterns for systems built on events — pub/sub, event sourcing, versioning, ordering, and eventual consistency — with the failure modes named up front.

---

# 1. Event Fundamentals

An event is a FACT that already happened ("OrderPlaced", "PaymentCaptured") — not a command ("placeOrder") and not a query.

Naming: past-tense, domain language, immutable once published. The publisher does not know or care who consumes.

Two delivery semantics:

- **At-least-once** (default for most buses) — duplicates possible; consumers MUST be idempotent.
- **Exactly-once** — usually a marketing term; achieved as at-least-once + idempotent processing + dedup, rarely as transport guarantee.

Design for at-least-once + idempotency. Everything else is optimization.

---

# 2. Pub/Sub vs Queue

| | Queue (work queue) | Pub/Sub (topic) |
|---|---|---|
| Semantics | One consumer per message (competing consumers) | All subscribers receive each message |
| Use | Work distribution: jobs, commands | Fan-out: notifications, projections, audit |
| Coupling | Producer knows queue exists | Producer knows topic only |
| Examples | SQS-class, Redis streams consumer groups | SNS/Kafka-class topics, event bus |

Common architecture: command goes to a queue for processing; resulting fact publishes to a topic for downstream consumers. Don't blur the two — mislabeling commands as events creates contracts no one can evolve.

---

# 3. Event Schema Versioning

**Problem:** producers and consumers deploy independently; schemas evolve.

**Rules:**

- Additive changes only by default (new optional fields). Never remove/rename/repurpose a field in place.
- Version in the event envelope: `specversion`, `eventtype` version suffix, or schema registry reference.
- Breaking change → new topic/type (`order.placed.v2`) with dual-publish and consumer migration window.
- Validate at the boundary (producer asserts; consumer enforces with a schema validator in CI for consumer contracts).
- Every event carries: id, type, source, timestamp, correlation/causation ids, tenant id, payload schema ref.

Contract tests (Pact-class) run against real consumers before producers deploy breaking changes.

---

# 4. Ordering Guarantees

**What's usually promised:** per-key ordering (same partition key) — NOT global ordering.

**Rules:**

- Choose the partition key from the business entity (order_id, tenant_id) — the thing whose order matters.
- Assume cross-key order is undefined — consumers must not depend on it.
- Out-of-order delivery happens (retries, multi-instance producers) — design consumers to be order-tolerant or detect gaps (sequence numbers per key when strict order is required).
- Never rely on broker ordering across different topics.

---

# 5. Event Sourcing (When and How)

**Store the facts, derive the state** — append-only event log as source of truth; current state = fold(events).

**Adopt when:** auditability is mandatory (finance, regulated), temporal queries matter ("state at time T"), multiple projections from same facts, or domain naturally event-centric.

**Avoid when:** simple CRUD suffices, projections are few and simple, or the team has no event-sourcing experience — the learning curve is steep.

**Requirements:**

- Snapshotting for performance (state folds get slow; snapshot + tail events).
- Upcasting strategy for old event versions when schema evolves.
- Projection rebuild tooling — you WILL rebuild projections; test rebuild time against RTO.
- Idempotent, deterministic handlers (same events → same state).

---

# 6. Eventual Consistency Handling

Between write and projection/read-model update, users may read stale data.

**Product-side:**

- Read-your-writes: route post-write reads to the source of truth, or show optimistic UI with honest "updating…" state.
- Surface propagation delays only when they confuse users (a confirmation page that says "processing" beats a silent stale list).
- Compensating flows for the classic races: double-spend, double-booking — use idempotency keys + reservation states.

**Engineering-side:**

- Lag monitoring per consumer group — lag is the health metric.
- Reconciliation jobs: compare source-of-truth counts vs projections daily; alert on drift.
- Poison messages: dead-letter after N attempts; never block the partition forever.

---

# 7. Outbox Pattern (Reliable Publish)

**Problem:** writing to DB and publishing an event are two operations — one succeeds, one fails → lost or phantom events.

**Solution:** write the event in the SAME transaction as the state change (transactional outbox table); a relay publishes outbox rows to the bus (poller or CDC like Debezium). Guarantees: if the state committed, the event publishes.

**Rules:** outbox rows get consumed idempotently downstream (at-least-once); monitor outbox age (relay failure = growing lag).

---

# 8. Consumer Checklist

- [ ] Idempotent: duplicate delivery produces same end state (dedup table or natural idempotency)
- [ ] Schema-validated with version tolerance
- [ ] Timeout + retry policy; poison → DLQ
- [ ] Correlation id propagated for tracing
- [ ] Lag metric + alert
- [ ] Handles out-of-order within key (or sequence-checks)
- [ ] Replay path tested (reprocess from offset)

---

# 9. Anti-Patterns

- Distributed monolith: events that require3 synchronous subscribers to finish — that's a workflow, use orchestration.
- Event as command with multiple handlers disagreeing — split topics by intent.
- Unbounded event growth without retention/archival policy.
- Building event sourcing because it looks impressive — adopt per the Section5 criteria.

---

# 10. Verification

- Kill a consumer → backlog builds → alert fires → replay catches up with zero duplicate effects (idempotency proven).
- Schema evolution test: producer adds field; old consumers unaffected (CI contract test).
- Rebuild projections from scratch within documented RTO — done once for real.
- Reconciliation job runs clean for30 days (or its findings are fixed).

---

END OF DOCUMENT
