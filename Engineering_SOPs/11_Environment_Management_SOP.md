# ENVIRONMENT MANAGEMENT SOP

Version: 1.0
Status: Official
Phase: 11 — Engineering SOPs
Authority: Mandatory

---

# Purpose

Define environments, their parity rules, and lifecycle — so "works on my machine" and "it worked in staging" mean reliable things.

---

# Scope

All shared environments: local dev, dev/test, staging, production, plus ephemeral preview environments where used.

---

# Roles

- **Platform** — provisions and maintains environments.
- **Service owners** — responsible for their app's health in each environment.
- **QA/Eng** — use environments per rules below; report drift.

---

# Prerequisites

- [ ] Environment inventory published (URLs, purpose, data policy, owner, refresh cadence)
- [ ] IaC defines environments — snowflake servers forbidden
- [ ] Production data never in non-prod (Section4)
- [ ] CI/CD pipelines deploy via the same path to all environments (no manual prod snowflakes)

---

# Procedure

## Environment Definitions

| Env | Purpose | Data | Who deploys | Who uses |
|---|---|---|---|---|
| Local dev | Individual development | Synthetic/seed | Developer | That developer |
| Dev/test | Integration, automated tests | Synthetic | CI (on merge) | Team |
| Staging | Pre-prod validation, QA | Production-SHAPED, synthetic content | CI (release candidate) | Team + QA |
| Production | Real users | Real | CI (gated) | Customers |

Ephemeral preview envs (per-PR): auto-created/destroyed, synthetic data, short-lived — never hold production data.

## Parity Rules

- **Same artifacts everywhere:** the exact build (image digest) that passed staging deploys to production — rebuilds introduce drift ("works on build A, deployed build B").
- **Config differs; code doesn't:** environment differences live in config (feature flags, endpoints), not conditional code paths (`if (env === 'prod')` scattered = bug farm).
- **Infrastructure parity:** same major versions (DB, runtime) across staging and prod — staging on old DB misses real issues.
- **Known accepted gaps documented** (scale, replicas) — undocumented gaps cause surprises; documented ones are choices.

## Provisioning & Changes

1. New environment: via IaC only; registered in inventory with owner + data policy.
2. Infra changes: IaC PR reviewed like code; applied by pipeline; manual console edits are drift (detected by drift-check job, reverted or absorbed into IaC).
3. Deprecation: inventory entry removed, resources destroyed, DNS/certs cleaned — zombie environments cost money and security surface.

## Refresh Cadence

- Staging database refreshed from production snapshot monthly or on-demand before major QA cycles — with all PII transformed/masked (Section4).
- Long-lived stale staging rots: unreproducible failures accumulate. If staging is chronically broken, fixing it is priority work — it's your only pre-prod truth.

---

# Verification

- Deploy pipeline shows same artifact digest moving staging → production.
- Drift-check job runs (manual console changes detected weekly).
- Environment inventory accurate (quarterly audit: URLs live, owners current, zombies killed).
- Staging data refresh + masking verified (no real PII found in non-prod — periodic scan).

---

# Rollback / Escalation

- Staging broken >1 day blocking releases → platform priority; consider ephemeral envs as workaround meanwhile.
- Production data found in non-prod → SECURITY incident: contain (isolate env), purge, assess exposure, rotate any credentials in the data, postmortem the pipeline gap that allowed it.
- Manual prod change outside pipeline → treated as production change violation: record, review, remediate process (the person isn't the issue; the missing path is).

---

# Related Documents

- Deployment SOP, Release Cut SOP, Production Data Change SOP
- Secret Management SOP (per-env credentials), Access Request SOP

---

END OF DOCUMENT
