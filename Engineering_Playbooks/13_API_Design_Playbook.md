# API DESIGN PLAYBOOK

Version: 1.0
Status: Official
Phase: 4 — Engineering Playbooks
Authority: Mandatory

---

# 1. Trigger

A new or changed API endpoint, event schema, or public function is proposed. Applies to HTTP/REST, gRPC, and message schemas consumed by more than one service. Internal-only helpers with a single caller are exempt but encouraged to follow the same conventions.

---

# 2. Roles

- **API Author** — writes the design note and implementation.
- **API Reviewer** — at least one engineer outside the immediate team for external-facing APIs; one inside for internal.
- **API Owner** — team accountable for the API's lifetime, deprecation, and support. Named at review time.

---

# 3. Resource Naming (REST)

- Nouns, plural, kebab-case in URLs: `/orders`, `/shopping-carts`, `/payment-intents`.
- Hierarchy shows ownership, max 2 levels: `/orders/{orderId}/line-items`. Deep nesting beyond 2 levels indicates a design problem — flatten with filters instead.
- Verbs are in HTTP methods, not paths: `POST /orders` (create), `GET /orders/{id}` (read), `PATCH /orders/{id}` (partial update), `DELETE /orders/{id}` (delete). Never `/createOrder`, `/getOrderStatus`.
- Sub-actions that are not resources: `POST /orders/{id}/cancellation` (creates a cancellation record) — acceptable. `POST /orders/{id}/cancel` — only if it does not create a record and has no meaningful response body beyond ack.
- Filter/sort/page via query string: `?status=open&sort=-createdAt&page=2&pageSize=50`.
- Consistent casing across the API. Query params and JSON fields: camelCase or snake_case — pick one per API and never mix.
- Avoid abbreviations except the established set (`id`, `url`, `uri`, `api`, `http`).

---

# 4. Versioning

**Scheme:** URL major version for breaking changes: `/v1/orders`, `/v2/orders`. Additive changes do not bump the version.

**What counts as breaking (requires v(N+1)):**
- Removing or renaming a field or endpoint.
- Changing a field's type or nullability in a way that rejects previously valid payloads.
- Tightening validation that rejects previously accepted requests.
- Changing the meaning of an existing field.

**What is additive (no version bump):**
- New optional request field with a safe default.
- New response field.
- New endpoint.
- New enum value **only if** consumers are documented to ignore unknown values; otherwise breaking.

**Version lifecycle:**
- Minimum support window for a version after its successor ships: 6 months (external APIs: 12 months).
- Both versions served in parallel during the window; no silent behavior differences beyond the documented changes.
- Version retirement announced via the deprecation policy (Section 8).

---

# 5. Pagination

Every list endpoint paginates. Unbounded lists are a production incident waiting to happen.

- **Default:** cursor-based for large or changing datasets (`?cursor=<opaque>&pageSize=50`).
- **Offset-based** only for small, stable, admin-style lists where page numbers matter to humans (`?page=1&pageSize=50`), with a documented max offset.
- **Defaults and caps:** default pageSize 25–50; hard cap 100–200 (state it); reject pageSize above the cap with a 400, do not silently clamp (silent clamping breaks client assumptions).
- **Response shape:** items array + pagination object (`nextCursor`, `hasMore`, `total` only if it can be computed cheaply and consistently).
- **Stable ordering:** every paginated list has a documented total order (usually `sort=-createdAt,id`). Ties must not cause items to be skipped or duplicated across pages — verify with a test at > 2× pageSize items.

---

# 6. Errors

**Shape (one envelope for the whole API):**
```json
{
  "error": {
    "code": "order_not_found",
    "message": "Order 123 does not exist or is not visible to this account.",
    "details": [{ "field": "orderId", "issue": "not_found" }],
    "requestId": "req_01HX..."
  }
}
```

**Rules:**
- `code` is a stable, machine-readable, snake_case string. Clients branch on `code`, never on `message`.
- `message` is human-readable, safe for end users (no stack traces, no SQL, no internal hostnames).
- `requestId` appears in every response (success and error) and in logs — the join key for support.
- HTTP status semantics used correctly: 400 malformed request, 401 unauthenticated, 403 authorized-but-forbidden, 404 not found (or hidden), 409 conflict, 422 semantic validation failure, 429 rate limited, 5xx server fault.
- Validation errors return **all** problems at once, not one per round trip.
- No 200 responses carrying an error body.

---

# 7. Idempotency and Safety

- **GET, HEAD, OPTIONS** must be safe: no state change, no side effects beyond logging/metrics.
- **PUT and DELETE** are idempotent: repeating produces the same end state.
- **POST** for non-idempotent creation accepts an `Idempotency-Key` header (or client-generated resource ID). The server stores the key with the response for ≥ 24 hours and replays the original response on retry with the same key. Document the retention window.
- **Retries:** clients may automatically retry idempotent operations and POSTs with an idempotency key. Document which operations are safe to retry; do not leave it to guesswork.
- **Concurrency:** PATCH documents optimistic concurrency (`If-Match` with an ETag or version field) when lost updates matter (inventory, balances, counters).
- **Timeouts:** document recommended client timeout per endpoint class (fast reads: 2–5 s; long operations: prefer 202 + polling or a job API).

---

# 8. Rate Limits

- Every public and partner API declares limits: requests per minute per API key and per user, burst allowance, and the 429 response contract.
- Response headers on every response: `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset` (or the RFC draft equivalent).
- 429 body includes `Retry-After`.
- Limits are per-tier (free/paid/partner) and documented in the API reference.
- Internal service-to-service calls have higher but still finite limits; unbounded internal calls are an outage risk.
- Rate-limit decisions are logged with key, route, and outcome for abuse analysis.

---

# 9. Deprecation Policy

1. **Announce** before implementation: changelog entry, email/notification to registered consumers, docs banner on the old surface.
2. **Sunset date** stated at announcement, ≥ the minimum window from Section 4.
3. **Dual-run:** old and new both function until sunset; old returns `Deprecation: true` and `Sunset: <HTTP-date>` headers.
4. **Usage monitoring:** track calls to the deprecated surface weekly. Below 1% of traffic for 2 consecutive weeks after the announced date → notify consumers again and confirm removal.
5. **Removal:** delete code, update docs, changelog entry `Removed`. Keep the error response (`410 Gone` with a pointer to the successor) for one further release so stragglers get a clear signal, not a connection reset.
6. **Emergency removal** (security issue): allowed with Engineering Lead approval; consumers notified same day; 410 handler ships in the same release.

---

# 10. Review Gate

No new or changed external/internal-consumer API merges without an API design note reviewed and approved. The note (in the PR or linked doc) contains:

- [ ] Resource names per Section 3; no verbs in paths.
- [ ] Breaking vs additive classification stated; version impact stated.
- [ ] Pagination design for any list endpoint.
- [ ] Error codes enumerated with meanings.
- [ ] Idempotency and retry behavior stated.
- [ ] Rate limits stated (or explicit "internal, unlimited" with justification).
- [ ] Deprecation plan if replacing an existing surface.
- [ ] Auth model: how the caller is identified and what they may access.
- [ ] Example requests/responses for the happy path and the top 3 errors.
- [ ] Owner team named.

**Approval:** API Reviewer approves; two approvals required for public/external APIs. Approval is recorded on the PR.

---

# 11. Escalation

| Condition | Escalate to | Time |
|---|---|---|
| Breaking change dispute with a consuming team | Architecture review (Phase 5) | 3 business days |
| Deprecation window dispute with a consumer | API Owner + consumer lead; default window applies if unresolved | 2 business days |
| Design note incomplete at review | Return to author; merge blocked | No escalation needed |
| Emergency security change to an API | Engineering Lead approves with post-hoc note | Immediate |

---

# 12. Verification

- Design note attached and approved on the PR.
- Contract tests cover the documented error codes and pagination stability.
- Deprecation headers verified for any deprecated surface.
- Owner team recorded in the API catalog.

---
END OF DOCUMENT
