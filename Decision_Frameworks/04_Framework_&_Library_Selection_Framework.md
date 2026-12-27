# FRAMEWORK & LIBRARY SELECTION FRAMEWORK

Version: 1.0
Status: Official
Phase: 5 — Decision Frameworks
Authority: Mandatory

---

# Purpose

Select frontend/backend frameworks and libraries with a repeatable screen — protecting against abandonment risk, bundle bloat, and paradigm debt.

---

# 1. Scope

Applies to: UI frameworks, state libraries, HTTP clients, ORMs, CSS systems, testing frameworks, and any dependency that becomes a load-bearing part of the codebase.

Does NOT apply to: small utility libs (still check license and maintenance, but lightweight review suffices).

---

# 2. Screening Gate (Pass/Fail)

1. License compatible (permissive preferred; copyleft evaluated for distribution model).
2. Active: releases/meaningful commits within last12 months; issue response visible.
3. Production-proven at scale class similar to ours (reference case required).
4. Fits the current stack paradigm — does not require rewriting working code.
5. Bundle/runtime cost acceptable (frontend: check real bundle impact; backend: dependency weight and startup cost).
6. Security: history of prompt CVE response; no known unfixable advisory.
7. Exit cost acceptable: what does removal cost in year2?

Fail any → document and reject or constrain usage.

---

# 3. Evaluation Criteria

| Criterion | Weight | Evidence required |
|---|---|---|
| Problem fit (does it solve OUR problem exactly) |25 | PoC spike |
| Maintenance health (contributors, release cadence, bus factor) |20 | Repo metrics, not stars |
| Developer experience (debugging, error messages, docs quality) |15 | Two engineers spike for a day |
| Ecosystem & integrations we need |10 | Checklist against our stack |
| Performance (measured on our workload) |15 | Benchmark of hot path |
| Long-term cost (updates, breaking changes, hiring) |15 | Estimate over3 years |

---

# 4. Evidence Rules

- Stars ≠ maintenance. Check: commit frequency, contributor diversity, time-to-close on issues, release notes quality.
- Docs ≠ working code. The spike decides — docs often describe aspirational features.
- "Industry standard" helps hiring and answers, but only counts if the standard fits the problem.
- One engineer's excitement is a signal to SPIKE, not to adopt.

---

# 5. Spike Protocol

- Time-box: one engineer, ≤2 days.
- Build the riskiest slice: the integration, the migration path, the performance hot path.
- Include: error handling, TypeScript types (if applicable), test running, build pipeline.
- Output: working code + a10-line verdict (fit, friction, surprises, recommendation).
- Spikes are throwaway — they do not become production code without re-implementation under normal review.

---

# 6. Adoption Constraints

When approved, the ADR must include:

- Exact packages and version policy (pinned? caret? lockfile mandatory).
- Golden-path usage examples in-repo (how WE use it — not just upstream docs).
- When NOT to use it (scope limits prevent scope creep of the dependency).
- Owner: who tracks upstream releases and security advisories.
- Review date: re-evaluate at major version or6–12 months, whichever first.

---

# 7. Decision Rules

- New paradigm for marginal gain → reject (cognitive load cost is ongoing).
- Two options score within5 points → choose the one with better docs and larger hiring pool.
- Popular-but-stale vs niche-but-thriving → spike both; maintenance trajectory beats current popularity.
- Utility library (dates, formatting) → strongly prefer platform built-ins; every dep is a future migration.
- Testing framework → choose the one the team will actually write tests in (DX matters more than theoretical power).

---

# 8. Multi-Library Hygiene

- One library per concern (one HTTP client, one date lib, one icon set) — duplicates are maintenance debt.
- Quarterly dependency review: dead deps removed, unused exports pruned, duplicates consolidated.
- Major upgrades scheduled proactively (within one major version) — deferred upgrades compound.

---

# 9. ADR Contents

- Screening results with evidence
- Spike verdicts
- Weighted scores with basis notes
- Adoption constraints (Section6)
- Rejected options + reconsideration triggers
- Review date

---

# 10. Verification

- Two engineers onboarded using only in-repo golden-path examples.
- Bundle/dep-size within the estimate (measure at adoption +6 months).
- No surprise breaking-change incidents in the first major-version cycle.
- Removal cost estimate revisited honestly at review date.

---

END OF DOCUMENT
