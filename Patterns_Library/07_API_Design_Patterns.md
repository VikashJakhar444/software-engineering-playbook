# API DESIGN PATTERNS

Version: 1.0
Status: Official
Phase: 9 — Patterns Library
Authority: Mandatory

---

# 1. Purpose

Conventions for designing HTTP/JSON (and RPC) APIs that are consistent, evolvable, and pleasant to consume.

---

# 2. Resource Naming

Rules:

1. Nouns, plural, lowercase, hyphen-separated: `/orders`, `/shopping-carts/{id}`.
2. Hierarchy expresses containment only one level deep when possible: `/orders/{id}/items`.
3. Actions that are not CRUD go through sub-resources or explicit verbs: `POST /orders/{id}/cancellations`.
4. No verbs in paths (`/getOrder`, `/order/delete`).
5. IDs are opaque to clients (UUID/ULID); never expose sequential integers externally.
6. Collections are plural even for singleton-like resources (`/users/{id}/profile`, not `/user-profile`).

```
GET    /v1/orders                 list
POST   /v1/orders                 create
GET    /v1/orders/{id}            read
PATCH  /v1/orders/{id}            partial update
DELETE /v1/orders/{id}            delete (soft-delete preferred)
POST   /v1/orders/{id}/refunds    sub-action
```

---

# 3. Pagination — Cursor vs Offset

| Aspect | Offset | Cursor |
|---|---|---|
| Stability under inserts/deletes | Skips/duplicates rows | Stable |
| Deep page performance | Degrades (O(n) scan) | O(1) with proper index |
| Random access ("page 7") | Yes | No |
| Implementation complexity | Low | Medium |
| Use for | Admin tables, shallow lists | Feeds, infinite scroll, large datasets |

**Rule:** default to cursor pagination for public APIs. Offset only for small, stable admin lists.

Cursor design:

```json
{ "items": [...], "next_cursor": "eyJpZCI6MTIzfQ", "has_more": true }
```

- Cursor is opaque, encodes the last sort key, URL-safe.
- Never expose raw offsets in cursors for large tables.
- Sort order must be total (add tie-breaker ID) or cursors skip rows.

---

# 4. Filtering, Sorting, Fields

**Filtering** — consistent operator syntax:

```
GET /v1/orders?status=paid&total[gte]=100&created_at[gte]=2026-01-01
GET /v1/orders?customer.name[contains]=smith
```

Rules: whitelist filterable fields; cap the number of filters (e.g., 10); reject unknown fields with `400` and the list of valid ones.

**Sorting:**

```
GET /v1/orders?sort=-created_at,total
```

Prefix `-` for descending. Whitelist sortable fields. Always append a unique tie-breaker.

**Sparse fieldsets:**

```
GET /v1/orders?fields=id,status,total
```

Reduces payload; response includes only requested fields plus `id` always. Document default fields.

---

# 5. HATEOAS Level

Practical guidance — adopt the level that matches your audience:

| Level | What links exist | Use when |
|---|---|---|
| 0 — None | None | Simple CRUD for internal services |
| 1 — URI templates | Hints in docs | Public REST APIs with SDKs |
| 2 — Resource links | `links` object per resource | Long-lived public APIs, hateoas value |
| 3 — Full controls | affordances guiding state transitions | Rarely justified in practice |

Recommended default: Level 1–2. `related` and `self` links in every resource; action links where transitions are discoverable.

```json
{
  "id": "ord_123",
  "status": "paid",
  "links": {
    "self": "/v1/orders/ord_123",
    "items": "/v1/orders/ord_123/items",
    "cancel": "/v1/orders/ord_123/cancellations"
  }
}
```

Emit `cancel` only when the state machine allows cancellation.

---

# 6. Versioning Strategies

| Strategy | Pros | Cons | Verdict |
|---|---|---|---|
| URL path (`/v1`) | Obvious, cacheable, easy routing | Proliferates versions | Default for breaking changes |
| Header (`Accept: application/vnd.x.v2`) | Clean URLs | Harder to test/debug, cache keys must include it | OK for media-type APIs |
| Query param | Simple | Pollutes URLs | Avoid |
| No version, additive-only | Zero migration cost | Cannot evolve freely | Combine with URL versioning for breaks |

**Rules:**

1. Additive changes (new optional fields, new endpoints) need no version bump.
2. Breaking changes: new path version, overlap window ≥ 6 months, deprecation headers (`Deprecation`, `Sunset`).
3. Never break in place; never silently change field meaning or type.

---

# 7. Error Envelope

One shape for all errors (cross-ref `09_Error_Handling_Patterns.md`):

```json
{
  "error": {
    "code": "ORDER_NOT_FOUND",
    "message": "Order ord_123 does not exist.",
    "status": 404,
    "details": [
      { "field": "order_id", "issue": "not_found" }
    ],
    "request_id": "req_01J...",
    "docs": "https://docs.example.com/errors/ORDER_NOT_FOUND"
  }
}
```

Rules:

1. `code` is stable, SCREAMING_SNAKE_CASE, machine-readable — never change its meaning.
2. `message` is human-readable, safe for end users, no stack traces, no internal hostnames.
3. `details` for field-level validation errors (form binding).
4. `request_id` matches server logs for support.
5. HTTP status reflects the class; body `code` is the specific reason.
6. Validation failures: `422` (or `400`) with per-field `details`.

---

# 8. Additional Conventions

- **Partial update:** `PATCH` with JSON Merge Patch semantics; document null handling (null = clear vs ignore).
- **Batch:** `POST /v1/orders:batchGet` with explicit limits (≤100 ids).
- **Idempotency:** `Idempotency-Key` header on all non-GET mutations (`06` §5).
- **Rate limit headers:** `RateLimit-Limit`, `RateLimit-Remaining`, `RateLimit-Reset`.
- **Timestamps:** RFC 3339 with offset; never epoch-only in public APIs.
- **Money:** integer minor units + currency code; never floats.
- **Empty lists:** `[]`, never `null`.

---

# 9. Review Checklist

1. Resource names follow §2.
2. Pagination default is cursor for large collections.
3. Filters/sorts/fields whitelisted.
4. Error envelope matches §7 with stable codes.
5. Versioning plan documented for breaking changes.
6. All mutations accept idempotency keys where duplicates are harmful.
7. OpenAPI spec updated in the same PR.

---

END OF DOCUMENT