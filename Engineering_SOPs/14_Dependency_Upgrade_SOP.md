# DEPENDENCY UPGRADE SOP

Version: 1.0
Status: Official
Phase: 11 — Engineering SOPs
Authority: Mandatory

---

# Purpose

Upgrade dependencies on a cadence with controlled risk — security patches fast, majors planned, abandoned dependencies handled — instead of the classic "we'll upgrade later" freeze.

---

# Scope

All direct and transitive dependencies: packages (npm/pip/etc.), base images, runtimes, internal libraries, platform services with versioned APIs.

---

# Roles

- **Dependency owner (per stack)** — runs cadence, reviews advisory scans.
- **Service owners** — upgrade their services; own fallout.
- **Security** — triages vulnerability advisories; sets patch SLAs.

---

# Prerequisites

- [ ] Automated update tooling configured (renovate/dependabot-class: grouped, scheduled, auto-PR)
- [ ] Vulnerability scanning in CI (advisory DB current)
- [ ] Test suite trustworthy (upgrades rely on regression coverage — flaky suite blocks confident upgrades)
- [ ] Owner assigned per dependency category (not "the team")

---

# Procedure

## Cadence

| Category | Cadence | Notes |
|---|---|---|
| Security patches (critical/high) | Per SLA: critical ≤72h, high ≤7 days | No scheduling luxury — expedite path |
| Patch/minor (auto-PR) | Weekly batch review | Merge when green |
| Major versions | Quarterly planned window | Migration notes + changelog review first |
| Base images/runtimes | Monthly patch; major per LTS calendar | Runtime majors = project, not chore |
| Full audit (dead/unused) | Quarterly | Remove before upgrading what you don't need |

## Upgrade Execution

1. Take the auto-PR (or branch): read changelog/migration guide for MAJORS — list breaking changes explicitly in PR description.
2. Run full test suite + build; for majors: also run the affected feature's integration/E2E paths manually once.
3. Check size/footprint impact (bundle size for frontend, image size for containers) — upgrades that double bloat get scrutiny.
4. Check transitive changes: lockfile diff summary (what ELSE moved — supply chain awareness).
5. Smoke-test critical journeys in staging (for majors: full QA pass).
6. Merge with normal PR rules; for grouped batches: one PR per dependency family (isolate blast radius — if batch fails, bisect cheaply).

## Security Patch Expedited Path

1. Advisory triaged: affected? (we use it? version range?) — false-positive noise ignored WITH recorded reasoning.
2. If affected: patch PR raised immediately; CI runs;1 approval (security or owner); merge + deploy per Deployment SOP (canary).
3. If no patch available: compensating control (config mitigation, WAF rule, feature disable) + documented risk acceptance with expiry; track vendor fix.
4. SLA clock starts at advisory publication — reported monthly.

## Abandoned Dependency Response

Signals: no release in18+ months, unresponsive maintainers, open critical issues rotting.

1. Evaluate: still works, acceptable risk → pin version + owner monitors for forks/CVEs; OR
2. Replace: evaluate alternatives (Technology Selection framework, compressed); OR
3. Fork with owner only if cost of replacement is proven high — fork is a maintenance commitment, name the owner.

## Lockfile Discipline

- Lockfiles committed; updates only via dependency PRs (never hand-edited).
- Reproducible builds verified: CI builds from lockfile, not ranges.
- Same lockfile everywhere — environment drift in deps = "works in staging" bugs.

---

# Verification

- Update-tool PR merge rate: >80% of safe auto-PRs merged within a week (low rate = broken tooling or broken tests — investigate).
- Zero dependencies past security SLA (monthly report green).
- Median dependency age <6 majors behind for direct deps (trended quarterly).
- Quarterly audit completed: dead deps removed (count recorded).

---

# Rollback / Escalation

- Upgrade breaks production → revert the PR (fast path; lockfile revert restores exact previous state — this is why lockfiles are sacred); incident only if user impact occurred.
- Security patch breaks compatibility → security + owner assess: patch with adaptation vs temporary mitigation (documented acceptance with expiry ≤7 days for critical).
- Transitive update introduces license violation → block merge, resolve license (compliance SOP) — license issues are hard stops, not warnings.
- Upgrade backlog >3 months of majors → escalate: schedule dedicated upgrade sprint (tech debt with interest — majors get harder every quarter).

---

# Related Documents

- License Compliance SOP, Technology Selection Framework
- Branching & Merge SOP (PR flow), Deployment SOP (canary rollout)
- Security Audit Playbook (advisory triage context)

---

END OF DOCUMENT
