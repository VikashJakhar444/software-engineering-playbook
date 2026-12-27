# CHANGE ADVISORY SOP

Version: 1.0
Status: Official
Phase: 11 — Engineering SOPs
Authority: Mandatory

---

# Purpose

Review high-risk changes before they ship — with a lightweight, fast gate that catches what code review alone misses (blast radius, sequencing, reversibility) — without becoming a committee that slows everything.

---

# Scope

Changes classified HIGH RISK (below). Everything else uses normal PR review — this SOP adds a gate for the changes where mistakes are expensive, not a universal slowdown.

---

# Roles

- **Requester** — submits the one-pager.
- **Advisory reviewer(s)** — tech lead + relevant specialist (security/SRE/data as applicable);2 reviewers for High.
- **Change authority** — final approver (engineering lead; data owner for data-class changes).
- **Emergency authority** — on-call lead can approve under incident conditions (Section5).

---

# Prerequisites

- [ ] Risk classification rules published (below) — every engineer can classify their change
- [ ] Advisory review slot: async by default (documented review within1 business day); sync meeting only when async fails
- [ ] Template: one-pager (below)
- [ ] Decision recorded in ticket (approve/conditional/reject + conditions)

---

# Procedure

## What Requires Advisory Review (High-Risk List)

- Production database schema changes beyond expand-contract safe patterns; any destructive migration
- Auth/authz model changes; permission system modifications
- Payment, billing, pricing logic
- Data deletion/retention pipeline changes
- Infrastructure topology (region, network, cluster) changes
- Public API breaking changes (version bumps, removals)
- Dependency major upgrades on critical-path services (security patches exempt — per Dependency SOP)
- Changes to logging/telemetry of security-relevant events
- Cross-service contract changes without full contract-test green status

Everything else: normal PR flow. If uncertain → classify up once, learn, refine the list.

## The One-Pager (Async — Max1 Page)

1. **What & why** — change in3 sentences; link to ticket/ADR
2. **Blast radius** — who/what is affected if this fails (users %, systems, tenants)
3. **Rollback** — exact reversal path + how long + tested?
4. **Sequencing** — deploy order, migration windows, flag states, feature flag plan
5. **Verification** — how we know it worked (metrics/signals to watch, for how long)
6. **Risks** — top2–3 + mitigations (honest — "none" is rarely true)

## Review (Within1 Business Day — Critical Path Changes:4 Hours)

Reviewers check the one-pager + the diff focus:

- Is blast radius stated and acceptable at THIS scale?
- Does rollback actually work (evidence: tested or clearly executable)?
- Sequencing gaps (old code vs new schema compatibility window)?
- Verification signals named — watchable on existing dashboards?
- Anything the PR review structurally can't see (coordination, timing, data)?

Decisions:

- **APPROVE** — proceed.
- **CONDITIONAL** — named conditions (flag off at ship, specific monitoring, DBA present for window) — recorded, verified at ship.
- **REJECT** — reason stated; rework path clear.

Reviewer disagreement → change authority decides (not endless debate).

## Record

Ticket updated: decision, reviewers, conditions, date. Linked from the PR (merge gate: advisory ticket approved before merge for flagged paths — CODEOWNERS/config enforcement where tooling allows).

---

# Verification

- Advisory decisions within SLA (tracked; >1 business day breaches reviewed).
- Post-incident audit: Sev-1/2 caused by a High-Risk change → was advisory done? If skipped/w rubber-stamped → fix process (not blame): template quality, reviewer engagement.
- Sample audit quarterly:10 High-Risk merges → advisory records exist and contain real content (not template-noise).
- List accuracy: advisory items reclassified based on incidents (list evolves).

---

# Rollback / Escalation

- Advisory needed urgently but reviewers unavailable → async escalation to change authority; if truly stuck >4h on release-critical: authority's decision with recorded rationale.
- Reviewer quality rubber-stamping detected → engage alternate reviewers; sampling shows the gate failing → tech lead re-trains the gate (gate health is a leadership metric).
- Emergency/incident changes: skip advisory, proceed under Incident SOP — PAPERWORK WITHIN24 HOURS: what/why/risk/verification (after-action advisory — retroactive honesty, not permission).
- Rejected change with business pressure → change authority + business owner decide jointly with documented risk acceptance (nobody silently absorbs the risk).

---

# Related Documents

- Release Cut SOP, Deployment SOP, Rollback SOP, Hotfix SOP
- Code Review Playbook (normal review vs this gate), ADR Template (big decisions pre-work)
- Risk vs Reward Framework (risk appetite context), Incident SOP (emergency path)

---

END OF DOCUMENT
