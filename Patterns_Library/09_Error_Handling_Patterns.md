# ERROR HANDLING PATTERNS

Version: 1.0
Status: Official
Phase: 9 — Patterns Library
Authority: Mandatory

---

# 1. Purpose

How errors are represented, propagated, translated, and surfaced. The cardinal rule: **never swallow an error.**

---

# 2. Error Codes vs Exceptions

| Mechanism | Use for | Languages |
|---|---|---|
| Exceptions | Exceptional conditions, invariant violations, rare failures | Java, Python, C#, JS |
| Return codes / Result types | Expected, frequent failures (not-found, validation) | Go, Rust, APIs |
| Error codes (string/enum) | Stable machine-readable identifiers at boundaries | All APIs |

**Rules:**

1. Inside a codebase, follow the language idiom — do not bolt Result types onto Java or exceptions onto Go.
2. At system boundaries (API, CLI, queue consumer), always translate to stable error codes.
3. Do not use exceptions for ordinary control flow (e.g., loop termination).
4. Expected failures at high frequency (validation) should not pay exception cost in hot paths.

---

# 3. Error Envelope (Cross-Ref `07`)

Every external error response uses the canonical envelope:

```json
{
  "error": {
    "code": "PAYMENT_CARD_DECLINED",
    "message": "Your card was declined.",
    "status": 402,
    "details": [{ "field": "card", "issue": "declined", "reason_code": "insufficient_funds" }],
    "request_id": "req_01J..."
  }
}
```

Rules:

1. `message` is user-safe; technical detail goes to logs keyed by `request_id`.
2. `code` never changes meaning; new situations get new codes.
3. Internal exception class names, SQL, and stack traces never cross the boundary.

---

# 4. Fail-Fast vs Graceful Degradation

**Fail-fast:** detect invalid state early and abort loudly.

- Use for: configuration errors at startup, corrupted invariants, programmer errors (assertions), schema mismatches.
- A service that starts with a broken config and fails on the 1000th request is a defect.

**Graceful degradation:** continue with reduced functionality.

- Use for: optional dependencies (recommendations service down → show catalog without recs), non-critical enrichment, read replicas unavailable (serve cached).
- Degradation must be deliberate, observable (metric/log), and documented per feature.

**Decision table:**

| Failure | Response |
|---|---|
| Invalid config | Fail startup (fail-fast) |
| Primary DB down | Fail requests with typed 503 (no silent wrong data) |
| Recommendation service down | Degrade: render without recommendations |
| Payment provider timeout | Fail the order (never assume success) |
| Non-critical analytics emit fails | Log + metric; proceed |

**Rule:** never degrade on money, security, or data-integrity paths.

---

# 5. Bulkhead (Error Context)

Bulkhead isolates failures so one overloaded subsystem cannot sink the whole app — full pattern in `10_Resilience_Patterns.md`. In error handling terms: errors in one pool/tenant/feature must not consume resources needed by others.

Error-handling requirements:

1. Per-bulkhead error counters and alarms.
2. Rejection errors are typed (`BULKHEAD_REJECTED`), not generic 500s.
3. Caller distinguishes "dependency failed" from "we are shedding you."

---

# 6. Error Translation Layers

Each layer translates errors into its own vocabulary; raw errors never cross layers.

```
DB error (SQLSTATE 23505)
  → repository layer: DuplicateKeyError
    → domain layer: EmailAlreadyRegistered
      → API layer: 409 CONFLICT code=EMAIL_ALREADY_REGISTERED
```

Rules:

1. Translation happens once per boundary; log the original with `cause`.
2. Map each known failure explicitly; unknown failures become `INTERNAL` with a generic message and a logged stack.
3. Never translate "not found" to "forbidden" or vice versa — information leaks and wrong semantics (`04` security).
4. Preserve causality: `new Error(msg, { cause: e })` / exception chaining.

---

# 7. Never Swallow — Concrete Prohibitions

1. Empty `catch` blocks are a review-blocking finding (engine rule C02).
2. Logging without a decision (continue/retry/abort) is incomplete handling — state what happens next.
3. `catch { return null }` at a boundary where callers expect success — return a typed result instead.
4. Swallowing errors in `finally` (masking the original exception).
5. Ignoring returned error values (`_ = doThing()` in Go) without justification.
6. Broad `catch (e)` that handles specific and generic failures identically — narrow it.

Acceptable minimal handling must at minimum: log with context (request_id, entity), increment a metric, and define the control flow consequence.

---

# 8. Retry-Friendly Errors

Not all errors are retryable. Classify:

| Class | Retry? | Examples |
|---|---|---|
| Transient | Yes | Timeout, connection reset, 429, 503, lock contention |
| Permanent | No | 400 validation, 403 auth, 404, schema mismatch |
| Ambiguous | Careful | Timeout after send — only with idempotency key (`06`) |

Error classification drives retry policy (`10_Resilience_Patterns.md`). Misclassifying permanent errors as retryable wastes capacity; misclassifying transient as permanent causes needless user failure.

---

# 9. Error Logging Standards

1. Log at the layer that can act on the error, or at the boundary that reports it — not both blindly (avoid duplicate noise).
2. Include: error code, request/correlation ID, entity IDs, duration.
3. Never log secrets, tokens, full PII payloads (`AI_Review_Engine/14`).
4. `ERROR` level means someone must look; warnings are not a dumping ground for swallowed errors.
5. Alert on error-rate change, not raw volume alone (baseline-relative).

---

# 10. Review Checklist

1. Every catch has a defined consequence.
2. Boundary errors translated to stable codes.
3. No raw internals leak to clients.
4. Retryable vs permanent classified.
5. Degradations are deliberate and metered.
6. Fail-fast on startup config problems.
7. Error metrics and alerts exist for critical paths.

---

END OF DOCUMENT