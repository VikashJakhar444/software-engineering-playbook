# RELEASE CUT SOP

Version: 1.0
Status: Official
Phase: 11 — Engineering SOPs
Authority: Mandatory

---

# Purpose

Cut a release candidate with clear criteria, freeze discipline, QA sign-off, and a structured go/no-go — so releases are boring events, not heroics.

---

# Scope

All releases to production following a cadence (weekly/fortnightly trains) or on-demand releases (which still use the same gates, compressed).

---

# Roles

- **Release owner** — runs the cut; owns the go/no-go recommendation.
- **QA lead** — sign-off on RC quality.
- **Product owner** — scope confirmation; final go for product-risk calls.
- **Engineering lead** — technical risk call.
- **On-call** — notified before/during/after; owns rollback readiness.

---

# Prerequisites

- [ ] Definition of done met for included PRs (tests, review, docs, flags for incomplete-but-merged work)
- [ ] Release notes drafted from merged PRs
- [ ] Feature flags state reviewed: what's ON for the release vs deferred
- [ ] Migrations in the release are expand-contract safe (see Deployment SOP)
- [ ] Rollback plan exists for this release (per-change, not generic)

---

# Procedure

## 1. Branch & Freeze (T-1 day)

1. Cut release branch from main (or use main-trunk with tag — pick ONE strategy team-wide).
2. Announce freeze: only release-critical fixes enter (bug fix + approval); features stop merging to the release.
3. Build RC artifact (the exact digest that will ship).

## 2. RC Verification

1. Deploy RC to staging automatically.
2. QA: regression suite green + exploratory pass on release scope + flag-config check (each flag default verified).
3. Smoke critical journeys on staging (signup, core action, checkout, admin — the E2E top list).
4. Migration rehearsal: run migrations against production-shaped staging copy; measure duration (must fit deploy window).
5. Open defects triaged: ship-blockers fixed and re-verified; known non-blockers documented in release notes.

## 3. Go/No-Go Meeting (15 min max — inputs ready beforehand)

Inputs: RC status, QA sign-off, open defects, migration timing, flag plan, rollback plan, on-call readiness, dependency/outage status.

Decide explicitly:

- **GO** — ship in window with on-call attentive first hour.
- **CONDITIONAL GO** — ship with named conditions (specific flag off, specific monitoring watched — conditions recorded, not verbal).
- **NO-GO** — date moved or scope cut; reasons recorded; next cut planned.

Product + engineering leads both hold veto. Silence ≠ approval — every attendee states go/no-go.

## 4. Ship

1. Deploy via pipeline only (staged rollout per Deployment SOP: canary → percentage → full).
2. Announce start in release channel with artifact digest + scope summary.
3. Watch: error rate, latency, key business metrics for first30–60 min (on-call + release owner active, not just paged-if-broken).
4. Feature flags flipped per plan (announce each flip in channel).

## 5. Close

1. Announce completion + digest + time.
2. Release notes published (user-facing changelog if applicable).
3. Post-release:1-hour watch completed clean → release closed; issues found → normal bug flow (rollback if severe, per Rollback SOP).
4. Retrospective triggers: any rollback, any SEV in release window, or every5th release (lightweight check: what slowed the cut?).

---

# Verification

- QA sign-off recorded (not assumed) before go/no-go.
- Migration rehearsal duration in ticket (fits window or split).
- First-hour monitoring evidence: metrics reviewed (channel message with link), not just absence of pages.
- Release notes exist and match what actually shipped (diff tag vs notes — audit occasionally).

---

# Rollback / Escalation

- Ship-blocker found during RC → fix in freeze branch (approval required), re-run affected QA — or drop scope if fix is risky (cut scope before cutting quality).
- No-go decision → communicate new date/scope same day; root-cause the cause (late feature merges? QA queue? infra?) — no-go without action items trains people to ignore the gate.
- Critical production defect post-release → Rollback SOP immediately; release owner coordinates, doesn't defend the release.
- Emergency release path → Hotfix SOP (bypasses train, not the gates).

---

# Related Documents

- Deployment SOP, Rollback SOP, Hotfix SOP
- Test Plan Template, Release Notes Template (Project Templates §07/§08)
- Monitoring & Alerting Playbook (first-hour watch signals)

---

END OF DOCUMENT
