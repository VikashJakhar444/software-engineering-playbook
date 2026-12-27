# TECHNOLOGY SELECTION FRAMEWORK

Version: 1.0
Status: Official
Phase: 5 — Decision Frameworks
Authority: Mandatory

---

# Purpose

Adopt technologies with evidence — maturity, fit, and operational reality — instead of novelty, conference hype, or single-blog enthusiasm.

---

# 1. Trigger

A new technology is proposed for: [language / framework / data store / infra tool / messaging / etc.].

No adoption proceeds without a completed evaluation and a proof of concept for anything touching production.

---

# 2. Screening Questions (Pass/Fail Gate)

Fail any → stop, document why, consider alternatives:

1. License compatible with our distribution model?
2. Active maintenance: releases within last12 months, responsive issue triage?
3. At least one credible production reference at comparable scale?
4. Does it solve a problem we ACTUALLY have at our scale (not anticipated scale)?
5. Can the team learn it within the sprint budget we're willing to spend?
6. Security posture: process for CVEs, sane defaults?
7. Lock-in acceptable: can we exit (data export, abstraction layer) if needed?

---

# 3. Evaluation Criteria (Weighted)

| Criterion | Weight | What "good" looks like |
|---|---|---|
| Problem fit |25 | Directly addresses the requirement; minimal glue |
| Maturity & stability |15 | Stable API/versioning policy; breaking changes rare and announced |
| Community & ecosystem |15 | Active contributors, plugins/integrations we need, hiring pool exists |
| Operational fit |15 | Observability, deploy story, our team's ops skills, failure modes documented |
| Performance (measured) |10 | Meets budget in OUR benchmark, not vendor benchmarks |
| Long-term maintenance |10 | Bus factor >1 in org; not a single-maintainer risk without a plan |
| Cost (3-year) |5 | License + infra + people; TCO not sticker price |

Weights sum100. Adjust before scoring; record why.

---

# 4. Proof of Concept (Mandatory for Production)

Minimum viable PoC:

- Implements the riskiest integration (the part most likely to fail).
- Runs against realistic data volumes (10% of projected is acceptable; toy data is not).
- Includes: failure handling, observability hooks, and a rollback-to-current-technology path.
- Time-boxed: ≤1 week for most tools. If the PoC can't finish in a week, the tech is too heavy for the problem.
- Produces a short report: what worked, what didn't, benchmark numbers, verdict.

A PoC that only demos the happy path is a demo, not a PoC.

---

# 5. Evidence Rules

- Vendor benchmarks: treat as claims; reproduce the critical numbers yourself.
- Blog posts by the vendor: marketing; weigh community issues/discussions higher.
- "Used by Google/Netflix": scale contexts differ from yours — relevance must be argued.
- Single enthusiastic engineer: not evidence; schedule pairing so knowledge isn't siloed.
- Absence of complaints in a young project: often means absence of users.

---

# 6. Team & Hiring Impact

- Learning curve: who becomes the first expert, and who is the second? (Bus factor rule: ≥2 after one quarter.)
- Hiring: does the local market supply this skill, or does every hire become a training program?
- Cognitive load: does it add a NEW paradigm to the stack, or fit existing patterns?
- If the answer requires the team to adopt an unfamiliar paradigm for marginal gain → strong negative signal.

---

# 7. Exit Strategy

Before adoption, write:

- Data export format and test it in the PoC (actually export).
- Abstraction points if lock-in risk is high (repository interface, message-bus adapter).
- Sunset cost estimate: weeks of work to remove, and what triggers the decision.

---

# 8. Decision Output

ADR contents:

1. Problem and constraints
2. Screening results (pass/fail with evidence)
3. Options scored against weighted criteria (table)
4. PoC results (numbers)
5. Decision + rejected alternatives and why
6. Exit strategy
7. Review date (typically at first scale milestone or6 months)

---

# 9. Adoption Rollout

1. One non-critical production use first (canary).
2. Document patterns: how to use it correctly in OUR codebase (golden path).
3. Add to the approved-technologies list with constraints (version policy, when NOT to use).
4. Second team adopts; retro on friction after60 days.
5. Full adoption only after two successful production uses.

---

# 10. Verification

Selection succeeded when:

- The PoC predictions matched production behavior.
- Two+ engineers can operate it; documentation exists in-repo.
- Cost and performance held within the evaluated envelope.
- The exit path exists on paper (and, ideally, was tested once).

---

END OF DOCUMENT
