# DISTRIBUTED SYSTEMS PATTERNS

Version: 1.0
Status: Official
Phase: 9 — Patterns Library
Authority: Mandatory

---

# 1. Purpose

Patterns for coordinating work across service boundaries where there is no shared memory, no global clock, and partial failure is the norm.

---

# 2. Saga

**Intent:** Maintain data consistency across services via a sequence of local transactions, each with a compensating action on failure.

**Context:** Multi-service workflows: order → payment → inventory → shipping, each owning its database.

**Problem:** A single ACID transaction cannot span services; 2PC is costly and fragile (see §3).

**Solution (choreography):** each service publishes an event; the next service reacts; on failure, compensating events flow backward.

**Solution (orchestration):** a central saga executor drives steps and issues compensations.

```text
ReserveInventory → ChargePayment → ConfirmOrder
       │                 │
       └─ release ←── refund (on failure)
```

**Consequences:**

- Gains: each service stays autonomous, no global lock, scales with the workflow.
- Costs: business state is eventually consistent; compensations must be designed for every step; debugging spans multiple services.

**Rules:**

1. Every step must be idempotent (`§5`).
2. Compensations are mandatory and tested — a saga without compensations is just a hope.
3. Prefer orchestration when the workflow has many steps or conditional branches; choreography when steps are few and owned by different teams.
4. Persist saga state — process crashes must not abandon half-completed workflows.

**Anti-pattern link:** "Compensation by hand" — failures requiring manual ops because compensations were never built.

---

# 3. Two-Phase Commit (and When Not To)

**Intent:** Atomic commit across multiple resource managers via prepare and commit phases.

**When it is legitimate:** Multiple databases or resources inside one trust domain you control (e.g., two DBs in one data center, XA-capable resources).

**When NOT to use:**

- Across service boundaries with independent teams/SLAs.
- Over unreliable networks with long-lived locks (coordinator failure blocks everything).
- High-throughput paths — prepare phase doubles latency.
- Cloud-native systems where the coordinator is a new single point of failure.

**Consequences if misused:** coordinator as SPOF, blocking on recovery, throughput collapse, operational pain.

**Rule of thumb:** prefer Saga (`§2`) for business workflows across services; reserve 2PC for infrastructure-level atomicity inside a single system.

**Anti-pattern link:** 2PC across microservices — a classic availability killer (`10_Resilience_Patterns.md` for the availability trade-off).

---

# 4. Outbox Pattern

**Intent:** Atomically write domain state and an outgoing event in the same local transaction, then relay the event asynchronously.

**Problem:** Writing to the DB and publishing to a broker are two operations — one succeeds, the other fails, and the system lies.

**Solution:**

```sql
BEGIN;
  UPDATE orders SET status='confirmed' WHERE id=$1;
  INSERT INTO outbox (id, aggregate_id, type, payload, created_at)
  VALUES ($2, $1, 'OrderConfirmed', $3, now());
COMMIT;
-- relay polls outbox (or uses CDC) and publishes to the broker
```

**Consequences:**

- Gains: atomic state+event, no dual-write bug, durable events.
- Costs: relay latency, at-least-once delivery (consumers must be idempotent), outbox table growth.

**Rules:**

1. Relay must be at-least-once; deduplicate downstream.
2. Order events per aggregate if order matters (sequence number).
3. Use CDC (transaction log tailing) for lower latency than polling when available.

**Anti-pattern link:** Dual-write (DB + broker in one request path) — the bug this pattern exists to prevent.

---

# 5. Idempotency Keys

**Intent:** Make repeated operations produce the same effect as a single execution.

**Context:** Retries are unavoidable (network timeouts, at-least-once delivery, user double-clicks).

**Problem:** Retry after a timeout where the first attempt actually succeeded → double charge, double ship.

**Solution:**

```python
# Client generates a key per logical operation
POST /payments
Idempotency-Key: 3f2a...

# Server: atomically insert key before processing
if not store.put_if_absent(key, request_hash):
    return store.get_result(key)   # replay previous result
result = process(request)
store.attach_result(key, result)
return result
```

**Rules:**

1. Key scope: per endpoint + principal; store with TTL (≥ 24 h for payments).
2. Same key + different payload → `409 Idempotency-Key conflict`.
3. Keys are client-generated, unique per logical intent (UUIDv4 or ULID).
4. Every consumer of at-least-once messages is idempotent — even without HTTP keys.

**Anti-pattern link:** Retrying non-idempotent operations (GET-with-side-effects, POST without keys).

---

# 6. Chain of Responsibility Across Services

**Intent:** Route a request through a sequence of services, each handling or forwarding, like middleware but distributed.

**Context:** Request enrichment pipelines (auth → tenant resolution → quota → rate limit → handler), API gateway filter chains.

**Consequences:**

- Gains: composable cross-cutting policy, each hop independently deployable.
- Costs: latency accumulates per hop; partial failure of a middle hop fails the whole request; debugging requires distributed tracing (`21`).

**Rules:**

1. Budget the total timeout across hops (see `10` timeout budget).
2. Keep the chain short (<5 hops); merge services that always co-fire.
3. Every hop must fail explicitly — never silently forward when its check fails.

**Anti-pattern link:** Chain sprawl — 12 gateway filters where nobody knows the effective order.

---

# 7. Circuit Breaker (Cross-Service)

**Intent:** Stop calling a failing dependency after a threshold, failing fast instead of exhausting resources.

**Full treatment:** `10_Resilience_Patterns.md` (states, thresholds, numbers).

**Distributed-specific rules:**

1. Breaker state is per-process; do not share via network (adds coupling).
2. Trip on both error rate AND latency — a slow dependency is a failing dependency.
3. When open, return a typed fallback or a clear `503` with `Retry-After`.
4. Half-open probes must be limited (one probe per interval).

**Cross-ref:** Saga compensation (`§2`) triggers when a breaker stays open on a critical step.

---

# 8. Decision Table

| Need | Pattern |
|---|---|
| Multi-service business transaction | Saga |
| Atomicity across local resources only | 2PC (limited contexts) |
| Atomic state + event publish | Outbox |
| Safe retries | Idempotency keys |
| Cross-service request pipeline | Distributed Chain of Responsibility |
| Isolate failing dependency | Circuit Breaker (`10`) |

---

# 9. Core Axioms

1. Partial failure is normal; every remote call can fail, time out, or duplicate.
2. At-least-once delivery + idempotent consumers is the default design.
3. Clocks disagree; use logical ordering (sequence numbers) where order matters.
4. Optimize for recovery, not for preventing every failure.

---

END OF DOCUMENT