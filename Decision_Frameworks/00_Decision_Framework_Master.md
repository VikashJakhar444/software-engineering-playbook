# DECISION FRAMEWORK MASTER

Version: 1.0
Status: Official
Phase: 5 — Decision Frameworks
Authority: Mandatory

---

# Purpose

Define how engineering decisions are made — consistently, reversibly where possible, and with a recorded rationale — so decisions scale with the team instead of bottling up in one person's head.

---

# 1. What a Decision Framework Is

A decision framework is a repeatable procedure: inputs → criteria → options → evaluation → decision → record.

It is NOT a decision made for you. It structures judgment so that:

- The same question produces comparable answers over time.
- Bias (recency, loudest voice, sunk cost) has less room to operate.
- Future maintainers understand WHY, not just WHAT.

---

# 2. Decision Classes

| Class | Examples | Reversibility | Process |
|---|---|---|---|
| One-way door | Data model core, auth model, public API contract | Hard to reverse | Full framework + ARB approval |
| Two-way door | Library choice, UI pattern, cache strategy | Cheap to reverse | Lightweight scoring, tech lead decides |
| Emergency | Sev-1 mitigation | Reversible later | Decide now, record within24h, review in retro |

Misclassifying a two-way door as one-way causes paralysis. Misclassifying one-way as two-way causes disasters. When uncertain, treat as one-way until proven otherwise.

---

# 3. The Standard Procedure

1. **Frame** — one-sentence decision statement: "We must choose X to achieve Y under constraint Z."
2. **Constraints** — non-negotiables (budget, deadline, compliance, team skills).
3. **Options** — minimum two viable options (if only one exists, it's not a decision; it's a plan).
4. **Criteria** — weighted evaluation factors derived from constraints (not from preferred option).
5. **Evaluate** — score each option against criteria with evidence; mark unknowns explicitly.
6. **Decide** — the named decision owner chooses; dissent recorded.
7. **Record** — ADR or decision log entry (Section6).
8. **Review** — set a date to check the outcome against expectation (two-way doors: soon; one-way: next milestone).

---

# 4. Scoring Method

- Criteria:3–7 (more than7 dilutes focus).
- Weights: sum to100, set BEFORE scoring options.
- Scores:1–5 per criterion with a one-line evidence note (score without evidence is a guess — label it).
- Unknowns: score as "UNKNOWN" — do not silently assume best case; the risk of unknowns becomes a criterion of its own.
- Decision: highest weighted score OR explicit override (override requires stating which criterion was overridden and why).

---

# 5. Who Decides (RACI)

- **Responsible** — does the analysis.
- **Accountable** — one person, decides. Never a committee for the final call.
- **Consulted** — experts who must be asked (security for auth, SRE for infra).
- **Informed** — affected teams after the decision.

Decision owner by class:

- Architecture/one-way door → Architect (with ARB consult)
- Technology adoption → Tech Lead
- Scope/product → Product Owner
- Security exception → Security Lead
- Trade-off between teams → Sponsor

Escalation: if the accountable person lacks information or authority, escalate within one business day with the analysis attached — not with an open question.

---

# 6. Decision Record (ADR)

Every one-way door and every contested two-way door gets an ADR:

- Status: proposed / accepted / superseded
- Context: the forces at play (constraints, scale, team)
- Options considered: each with pros/cons
- Decision: what was chosen
- Consequences: what becomes easier/harder; risks accepted
- Compliance: how we'll know it worked (review date)

ADR length target: one page. If it needs more, the decision needs decomposition.

---

# 7. Bias Defenses

- **Sunk cost** — evaluate future value only; past spend is not a criterion.
- **Loudness** — silent scoring first, then discussion (written before verbal).
- **Recency** — reference the original criteria, not the last incident.
- **Anchoring** — generate options independently before comparing.
- **Optimism** — require the failure mode of each option ("how does this break?").
- **Consensus drift** — the accountable owner decides after consult; agreement is a bonus, not a requirement.

---

# 8. When to Reopen a Decision

Reopen only when:

- New information materially changes the criteria (not just new opinion).
- The review date arrives and metrics contradict the expected outcome.
- A constraint that was fixed has changed (scale, regulation, team).

Otherwise: implement the decision with conviction. Constant reopening is decision avoidance.

---

# 9. Verification

Decision-making is healthy when:

- Decisions are made at the right level without week-long queues.
- ADRs exist for every major choice, findable in one search.
- Post-decision reviews happen and occasionally change course — proving they're honest.
- New engineers can explain "why we chose X" from the record alone.

---

# 10. Framework Index

| # | Framework | Decision it serves |
|---|---|---|
|01 | Build vs Buy | Make internally or purchase |
|02 | Technology Selection | Adopt a technology |
|03 | Database Selection | Pick a data store |
|04 | Framework & Library Selection | Pick client/server frameworks |
|05 | Architecture Style Selection | Monolith vs services vs events |
|06 | Repository Strategy | Monorepo vs polyrepo |
|07 | Rewrite vs Refactor | Rebuild or improve in place |
|08 | Scalability vs Simplicity | Invest early or defer |
|09 | Sync vs Async | Communication style |
|10 | Cloud Provider Selection | Choose a cloud |
|11 | Develop vs Integrate | Build, buy, or open source |
|12 | Risk vs Reward | Accept or mitigate risk |
|13 | Vendor Selection | Choose a supplier |
|14 | Prioritization | What to work on next |
|15 | Sunset vs Maintain | Retire or keep a system |

---

END OF DOCUMENT
