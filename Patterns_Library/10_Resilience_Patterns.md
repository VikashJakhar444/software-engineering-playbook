# RESILIENCE PATTERNS

Version: 1.0
Status: Official
Phase: 9 — Patterns Library
Authority: Mandatory

---

# Purpose

Patterns that keep systems working when parts of them fail — retry, circuit breaker, bulkhead, timeout budgets, fallback, and rate limiting — with concrete numbers instead of folklore.

---

# 1. Retry (with Backoff + Jitter)

**Problem:** Transient failures (network blips, brief overload) shouldn't fail the whole operation — but naive retries amplify outages.

**Solution:** Retry only idempotent operations, with exponential backoff and full jitter.

```
delay = random(0, min(cap, base ×2^attempt))
Recommended: base=250ms, cap=30s, max attempts=3–5
Full jitter (random between0 and computed delay) beats equal jitter — it de-synchronizes retry storms.
```

**Rules:**

- Retry ONLY when the failure is transient (timeout, connection reset,429,503) — not on4xx (except429) or validation errors.
- Idempotency key on every retried write — the first attempt may have succeeded even though the response was lost.
- Total retry time must fit the caller's timeout budget (Section4) — retries inside retries compound.
- Cap attempts. Infinite retry = infinite queue.

**Consequences:** smoother recovery; adds latency on failures; requires idempotency discipline.

---

# 2. Circuit Breaker

**Problem:** When a dependency is failing, continuing to call it wastes resources, delays callers, and prevents recovery.

**Solution:** A breaker wraps the call with three states:

```
CLOSED    → requests pass through; failures counted
OPEN      → requests fail fast immediately (no call made)
HALF-OPEN → after cooldown, a small number of probe requests; success → CLOSED, failure → OPEN
```

**Concrete defaults:**

- Trip: ≥5 failures within10s OR error rate >50% over20 requests in10s (tune to volume).
- Cooldown:10–30s initial, optionally exponential on repeated trips.
- Half-open probes:1–3 concurrent.
- Response when open: fast failure with a typed error the caller handles via fallback — NOT a hang.

**Rules:**

- Per-dependency breakers (one flaky service doesn't trip everything).
- Track state transitions in logs/metrics — an invisible breaker is untestable.
- Breakers need a watchdog: open for >5 minutes pages someone.

**Consequences:** protects the caller, gives the dependency room to recover; requires a designed fast-fail path.

---

# 3. Bulkhead

**Problem:** Exhaustion in one area cascades to the whole system.

**Solution:** Isolate pools so failure stays contained:

- **Thread/connection pools per dependency** — a slow DB can't consume every worker thread waiting on it.
- **Concurrency limits per endpoint class** — expensive endpoints (reports, exports) get their own budget.
- **Tenant isolation** — per-tenant concurrency caps (see Multi-Tenancy blueprint).

**Rules:** size pools from measured latency × target throughput (Little's Law: concurrency = throughput × latency); overflow gets shed (429/503) — not queued infinitely.

**Consequences:** predictable degradation; slightly lower peak utilization (waste in idle partitions is the price).

---

# 4. Timeout Budgets

**Problem:** Unbounded waits pile up threads and turn partial failures into total outages.

**Solution:** Every remote call has a timeout. Timeouts cascade downward:

```
API total budget:1000ms
├─ auth check:100ms
├─ service A:300ms
├─ service B:300ms
└─ DB query:150ms (with its own statement timeout)
```

Rules:

- Child timeout < parent remaining budget — never equal or larger.
- Set at BOTH layers: client-side timeout AND server-side work limits (statement timeouts, job limits).
- Prefer hedged calls or fallbacks over raising timeouts.
- A timeout means "unknown outcome" for writes — treat as retry-with-idempotency, not as failure.

**Consequences:** latency is bounded; some calls fail earlier — with honest errors instead of thread exhaustion.

---

# 5. Fallback

**Problem:** The primary path is unavailable; users still need something.

**Solution:** Define per-failure-mode fallbacks in priority order:

1. Cached/stale data (with visible freshness indicator if it matters)
2. Simplified path (fewer features, core works)
3. Degraded third-party substitute
4. Graceful error with honest messaging (never a blank crash)

**Rules:**

- Fallbacks are part of the design — specified in the PRD/design review, not invented during the incident.
- Every fallback has a freshness/expiry policy; serving week-old data as fresh is a lie.
- Circuit breaker OPEN → fallback path executes (they're designed together).
- Test fallbacks: kill the dependency in staging and watch what users see.

**Consequences:** availability improves; complexity grows — each fallback needs its own tests and monitoring.

---

# 6. Rate Limiting

**Problem:** Uncontrolled demand (abuse, spikes, buggy clients) starves everyone.

**Solution:** Limit at every ingress, with algorithms matched to need:

- **Token bucket** — allows bursts up to bucket size, sustained rate otherwise (API default).
- **Fixed window** — simple; boundary bursts are the known flaw.
- **Sliding window log** — accurate but memory-heavy; for strict limits.
- **Leaky bucket** — smooths output (payment/queue shaping).

**Defaults:** per-user AND per-tenant AND global limits; response429 with Retry-After; headers showing remaining/reset.

**Rules:** limits enforced BEFORE expensive work (auth first, then limit, then business logic); internal calls have higher limits than external; alerts when limit-hit rate spikes (attack or bug signal).

**Consequences:** fairness and protection; legitimate power users may need limit raises — make that path easy.

---

# 7. Composition (How They Work Together)

```
Caller
 → Timeout budget
   → Circuit breaker (per dependency)
     → Bulkhead pool (per dependency)
       → Retry w/ jitter (idempotent ops only)
         → Primary call
       ← fallback on failure/open
```

Each layer has ONE job. Design them together — a retry without a timeout amplifies outages; a breaker without a fallback just moves the error.

---

# 8. Testing Requirements

- Inject failures per pattern: kill dependency (breaker opens), delay responses (timeouts), flood requests (limits).
- Assert: fast-fail latency when open, fallback content, no thread leak, metrics recorded.
- Game days: run the top3 failure scenarios quarterly for critical paths.

---

# 9. Verification

- Every remote call site: timeout set? retry policy explicit? idempotent?
- Breaker state visible on dashboards with alerts on prolonged OPEN.
- Fallback behavior confirmed by test, not assumption.
- Load test proves bulkhead shedding works under dependency slowdown.

---

END OF DOCUMENT
