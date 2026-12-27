# API DOCUMENTATION TEMPLATE

Version: 1.0
Status: Official
Phase: 10 — Project Templates
Authority: Mandatory

---

# 1. API Overview

| Field | Value |
|---|---|
| API name | <name> |
| Base URL (production) | `https://api.<domain>/v1` |
| Base URL (staging) | `https://staging.api.<domain>/v1` |
| Version | <semver> |
| Status | Draft / Stable / Deprecated |
| Owner | <team> |
| Last updated | <YYYY-MM-DD> |
| Machine-readable spec | [openapi.yaml](openapi.yaml) |

*This document is the human-readable companion to the OpenAPI (or GraphQL / gRPC) specification. The specification file is the source of truth for schemas; this document carries examples, guidance, and operational notes. Keep them in sync — a mismatch is a documentation defect.*

**Authentication:** see section 3.
**Rate limits:** see section 7.
**Error format:** see section 6.

---

# 2. Getting Started

*Three steps from zero to a first successful call.*

1. Obtain credentials: request a client ID and secret via <process / portal>.
2. Authenticate: `POST /oauth/token` — see section 3.
3. Call the example endpoint below.

```bash
curl -X GET "https://api.<domain>/v1/resources" \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H "Accept: application/json"
```

**Successful response (200)**

```json
{
  "items": [],
  "next_cursor": null
}
```

---

# 3. Authentication and Authorization

| Mechanism | When to use |
|---|---|
| OAuth 2.0 client credentials | Server-to-server |
| Bearer token (user context) | Applications acting on behalf of a user |
| API key header | <if applicable: low-risk read endpoints only> |

**Token request**

```bash
curl -X POST "https://api.<domain>/oauth/token" \
  -H "Content-Type: application/json" \
  -d '{"client_id":"<id>","client_secret":"<secret>","grant_type":"client_credentials"}'
```

**Token lifetime:** <minutes>. Refresh before expiry; treat `401` as a signal to re-authenticate.

**Scopes / permissions:** <list, e.g., `orders:read`, `orders:write`>. Every endpoint documents its required scope.

---

# 4. Endpoint Reference

*Repeat this block for every endpoint. Keep the order grouped by resource.*

---

## 4.1 List resources

`GET /resources`

Returns a paginated list of resources visible to the caller.

**Required scope:** `resources:read`

**Query parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `limit` | integer | No | `20` | Page size, max `100` |
| `cursor` | string | No | — | Opaque pagination cursor |
| `status` | string | No | — | Filter: `active`, `archived` |

**Example request**

```bash
curl -X GET "https://api.<domain>/v1/resources?limit=2&status=active" \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```

**Example response — 200**

```json
{
  "items": [
    { "id": "res_01H...", "name": "Example", "status": "active" }
  ],
  "next_cursor": "eyJvIjoxfQ=="
}
```

**Errors:** `401`, `403`, `429` — see section 6.

---

## 4.2 Create resource

`POST /resources`

**Required scope:** `resources:write`

**Request body**

| Field | Type | Required | Description |
|---|---|---|---|
| `name` | string(1–120) | Yes | Human-readable name |
| `status` | string | No | Default `active` |

**Example request**

```bash
curl -X POST "https://api.<domain>/v1/resources" \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name":"Example"}'
```

**Example response — 201**

```json
{
  "id": "res_01H...",
  "name": "Example",
  "status": "active",
  "created_at": "2026-01-15T10:30:00Z"
}
```

**Errors:** `400` (validation), `401`, `403`, `409` (duplicate), `429`.

---

## 4.3 Get resource

`GET /resources/{id}`

**Required scope:** `resources:read`

**Example response — 200:** single resource object.
**Errors:** `401`, `403`, `404`.

---

## 4.4 Delete resource

`DELETE /resources/{id}`

**Required scope:** `resources:write`

**Behaviour:** soft delete; resource is retained for <retention period> and can be restored by support within that window.

**Example response — 204:** empty body.
**Errors:** `401`, `403`, `404`.

---

# 5. Pagination, Filtering, and Idempotency

- **Pagination:** cursor-based; never offset. Always pass `next_cursor` back until `null`.
- **Filtering:** documented per endpoint; unknown filters return `400`.
- **Idempotency:** `POST` endpoints accept an `Idempotency-Key` header. Replays within <24 hours> return the original response instead of creating duplicates.

---

# 6. Errors

**Error envelope (all non-2xx responses)**

```json
{
  "error": {
    "code": "invalid_argument",
    "message": "name must be 1-120 characters",
    "details": [ { "field": "name", "issue": "too_long" } ],
    "request_id": "req_01H..."
  }
}
```

| HTTP status | `code` | Meaning | Client action |
|---|---|---|---|
| 400 | `invalid_argument` | Request failed validation | Fix payload per `details` |
| 401 | `unauthenticated` | Missing or expired token | Re-authenticate |
| 403 | `permission_denied` | Scope or role insufficient | Request access |
| 404 | `not_found` | Resource does not exist | Verify ID |
| 409 | `conflict` | Duplicate or state conflict | Refresh and retry |
| 429 | `rate_limited` | Quota exceeded | Back off per `Retry-After` |
| 500 | `internal` | Unexpected server error | Retry with backoff; report if persistent |

Always log `request_id` when reporting errors.

---

# 7. Rate Limits

| Plan / client type | Requests per minute | Burst |
|---|---|---|
| <tier> | <N> | <N> |

Headers on every response: `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`.

On `429`: honour `Retry-After`; exponential backoff with jitter is required for automated clients.

---

# 8. Deprecation and Versioning

- Breaking changes require a new major version under `/v2`.
- Deprecated endpoints are announced here and via <channel> at least <90 days> before removal.
- Sunset dates are given in the `Sunset` response header.

| Endpoint / field | Deprecated since | Sunset | Replacement |
|---|---|---|---|
| | | | |

---

# 9. Changelog

| Date | Version | Change |
|---|---|---|
| <YYYY-MM-DD> | 1.2.0 | Added `status` filter to list endpoint |
| | 1.1.0 | Added idempotency support |
| | 1.0.0 | Initial public release |

---

# 10. Machine-Readable Specification

- OpenAPI file: `openapi.yaml` in the repository root of this API.
- Validation: CI fails the build if the spec is invalid or if implementation routes drift from the spec.
- Generated reference site: <URL, if applicable>.

---

# 11. Self-Check Before Publishing

- [ ] Every endpoint has auth scope, request example, response example, and error list.
- [ ] Examples are copy-paste runnable and return real values in staging.
- [ ] Error codes table matches actual implementation.
- [ ] Rate limits documented with headers.
- [ ] `openapi.yaml` updated and CI validation green.
- [ ] Changelog entry added.

---
END OF DOCUMENT
