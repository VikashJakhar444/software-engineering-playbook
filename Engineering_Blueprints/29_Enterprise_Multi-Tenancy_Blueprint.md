# 29_Enterprise_Multi-Tenancy_Blueprint.md

# ENTERPRISE MULTI-TENANCY BLUEPRINT

Version: 1.0

Status: Production Ready

Blueprint Type:

Product Blueprint

Priority:

High

Applies To:

- B2B SaaS Platforms
- Enterprise Applications
- White-Label Products
- Marketplaces
- Multi-Brand Platforms
- Agency Platforms
- Franchise Systems
- Regulated Industry Platforms (Healthcare, Finance, Government)

---

# Purpose

This Blueprint defines the complete architectural specification for building an enterprise-grade multi-tenant system where a single deployment serves many isolated customers (tenants).

Multi-tenancy is not a feature.

It is a foundational architectural decision.

The wrong isolation model produces security breaches, data leaks, noisy-neighbor failures, and regulatory violations. The right model enables secure scale, per-tenant customization, and predictable cost.

This Blueprint is mandatory for any system where multiple organizations, customers, or brands share one application instance.

---

# 1. Core Requirements

Every multi-tenant system must satisfy:

Tenant Isolation

- No tenant may read, write, or delete another tenant's data under any condition.
- Isolation is enforced at every layer: database, application, cache, queue, storage, logs, and APIs.

Tenant Identity

- Every request carries an unambiguous tenant context from authentication to persistence.
- Tenant context is never inferred from client-supplied fields alone.

Resiliency

- One tenant's load, corruption, or malicious behavior must not degrade other tenants.

Customization

- Branding, configuration, feature flags, and optional modules vary per tenant without forks.

Compliance

- Data residency, retention, and audit requirements are satisfiable per tenant.

---

# 2. Isolation Models

## 2.1 Model A — Shared Database, Shared Schema (Discriminator Column)

Every table carries a mandatory tenant_id column.

| Criterion | Assessment |
|---|---|
| Cost | Lowest |
| Density | Highest |
| Isolation | Application-enforced |
| Complexity | Low |
| Best for | SMB SaaS, early stage, many small tenants |

Rules:

- tenant_id is NOT NULL on every tenant-owned table.
- Every query includes tenant_id in the WHERE clause.
- Database-level row security (PostgreSQL RLS) is required as a second enforcement layer.
- Cross-tenant queries are prohibited outside audited admin tooling.

## 2.2 Model B — Shared Database, Schema-per-Tenant

Each tenant receives a dedicated schema in one database.

| Criterion | Assessment |
|---|---|
| Cost | Medium |
| Density | Medium |
| Isolation | Database-enforced |
| Complexity | Medium |
| Best for | Mid-market, stronger compliance needs |

Rules:

- Schema migration tooling must handle N schemas without downtime.
- Connection routing resolves tenant → schema before query execution.
- Schema sprawl limits: define a hard cap per database instance with sharding plan.

## 2.3 Model C — Database-per-Tenant

Each tenant receives a dedicated database.

| Criterion | Assessment |
|---|---|
| Cost | Highest |
| Density | Lowest |
| Isolation | Strongest |
| Complexity | High (ops overhead scales with tenants) |
| Best for | Enterprise, regulated, large strategic accounts |

Rules:

- Automated provisioning is mandatory — manual database creation does not scale.
- Fleet-wide operations (backup, patch, monitoring) are automated per instance.
- Consider hybrid: strategic tenants get dedicated databases, others share.

## 2.4 Selection Rules

Choose the weakest isolation that satisfies compliance and contractual obligations.

Upgrade a tenant's isolation model without migration downtime using the strangler approach: provision the stronger model, dual-run, cut over, decommission.

---

# 3. Tenant Resolution

## 3.1 Resolution Order

1. Authenticate credentials (JWT, API key, session).
2. Extract tenant claim from the verified token — never from the request body.
3. Load tenant configuration (plan, features, isolation mode) from a tenant registry.
4. Attach tenant context to the request context.
5. Propagate tenant context through every layer: service → repository → cache key → queue message → storage path.

## 3.2 Hard Rules

- Anonymous requests resolve to no tenant and access only public resources.
- Cross-tenant access attempts are denied and logged as security events.
- Tenant context is immutable for the request lifetime.
- Background jobs embed tenant_id in the job payload; workers rehydrate context from it.
- Cache keys ALWAYS begin with the tenant scope: tenant:{id}:resource:{key}.
- Object storage paths are tenant-prefixed: /tenants/{tenant_id}/...

---

# 4. Data Layer Design

## 4.1 Mandatory Schema Rules

- Every tenant-owned table: tenant_id NOT NULL, indexed as the leading column of composite indexes.
- Foreign keys are scoped: the FK pair includes tenant_id to prevent cross-tenant references.
- Soft deletes carry deleted_at; purge jobs honor tenant retention policy.
- Unique constraints include tenant_id: UNIQUE (tenant_id, email) — not UNIQUE (email).

## 4.2 Row-Level Security (Shared Schema)

Defense in depth requires database enforcement:

- Enable RLS on all tenant tables.
- Set the tenant context per connection/transaction from the application.
- Deny-by-default: policies allow only rows matching the current tenant.
- Integration tests must prove cross-tenant SELECT returns zero rows.

## 4.3 Cross-Tenant Analytics

Aggregate analytics never query tenant tables directly.

- Route through an analytics store or materialized views designed for cross-tenant aggregation.
- Analytics access is a separate, audited privilege.

---

# 5. Application Layer

## 5.1 Tenant Context Object

Every request carries a TenantContext:

- tenant_id
- plan / tier
- feature flags
- isolation mode
- data residency region
- branding config
- quota limits

## 5.2 Feature Flags Per Tenant

- Feature resolution: global default → plan → tenant override.
- Flags are evaluated server-side; the client never decides entitlements.
- Flag changes are versioned and audited.

## 5.3 Quotas & Limits

Enforce per-tenant quotas: API rate, storage, seats, compute.

- Return HTTP429 with Retry-After on rate violations.
- Soft warnings before hard limits; admin notifications at80%.
- Quota enforcement lives in shared middleware, not per-endpoint logic.

---

# 6. Background Processing

- Every queue message includes tenant_id.
- Workers process jobs within the tenant context (correct schema, correct credentials).
- Fair scheduling prevents one tenant from monopolizing workers: weighted queues or per-tenant concurrency caps.
- Scheduled jobs (reports, exports) are fanned out per tenant with retry isolation — one tenant's failure never blocks the fleet.

---

# 7. Logging, Auditing & Observability

- Every log line carries tenant_id as a structured field.
- Per-tenant dashboards: latency, errors, quota usage, active users.
- Audit log entries record: actor, tenant, action, target, timestamp, result.
- Security events (cross-tenant denial, quota abuse, auth failures) alert the security channel.
- Log retention follows the strictest tenant's requirement.

---

# 8. Customization & Branding

- Branding assets (logo, colors, domain) stored per tenant, served via tenant-scoped CDN paths.
- Custom domains: automated DNS verification, TLS certificate provisioning (ACME), and routing to the correct tenant.
- Email templates resolve branding at send time from tenant config.
- No per-tenant code forks. Customization is configuration, never divergence.

---

# 9. Provisioning & Lifecycle

## 9.1 Provisioning Steps (Automated)

1. Create tenant registry record.
2. Provision data store (schema/database per isolation model).
3. Run migrations scoped to the new tenant.
4. Seed default config, roles, and feature flags.
5. Create admin account (invite flow).
6. Register domain/branding if provided.
7. Emit TenantProvisioned event.

Target: complete within minutes with zero manual steps.

## 9.2 Suspension & Offboarding

- Suspension: block authentication and writes, preserve data, allow admin export.
- Offboarding: export data package → revoke access → purge after contractual retention window → emit TenantPurged event with proof of deletion.
- Deletion is verifiable: purge jobs produce per-tenant deletion certificates in the audit log.

---

# 10. Security Checklist

- [ ] tenant_id enforced in every query and enforced by RLS (shared schema)
- [ ] Tenant context from verified tokens only
- [ ] Cache keys and storage paths tenant-scoped
- [ ] Cross-tenant access attempts denied + alerted
- [ ] Per-tenant encryption keys where contractual (CMK)
- [ ] Admin tooling requires elevated, audited role for cross-tenant operations
- [ ] Penetration test includes horizontal privilege escalation tests per model
- [ ] Backup restore tested per tenant, not just per fleet

---

# 11. Failure Modes & Mitigations

| Failure | Impact | Mitigation |
|---|---|---|
| Missing tenant filter in a query | Cross-tenant leak | RLS + integration tests + code review gate |
| Tenant context lost in async job | Wrong-tenant write | Context required in job schema; validation on consume |
| Noisy neighbor saturates shared DB | Fleet-wide slowdown | Quotas, workload isolation, dedicated pools for large tenants |
| Partial provisioning failure | Broken new tenant | Idempotent, transactional provisioning with rollback |
| Orphaned resources after offboarding | Cost + compliance leak | Reconciliation job compares registry vs resources weekly |

---

# 12. Migration to Multi-Tenancy

Single-tenant systems adopt multi-tenancy in stages:

1. Add tenant_id to all tables (nullable first, backfill, then NOT NULL).
2. Introduce TenantContext through the application.
3. Enable RLS; run cross-tenant penetration tests.
4. Migrate existing customers into tenant records.
5. Enable per-tenant config and feature flags.
6. Decommission per-tenant deployments one at a time.

Each stage ships independently and is reversible.

---

# 13. Acceptance Criteria

The system is multi-tenancy ready when:

- Cross-tenant access is provably impossible in automated tests.
- A new tenant is provisioned automatically in minutes.
- One tenant's outage or abuse does not affect others.
- Per-tenant quotas, branding, and flags are demonstrable.
- Offboarding produces verified deletion evidence.
- Per-tenant cost is measurable.

---

END OF DOCUMENT
