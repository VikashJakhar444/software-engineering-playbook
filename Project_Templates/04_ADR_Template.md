# ARCHITECTURE DECISION RECORD (ADR) TEMPLATE

Version: 1.0
Status: Official
Phase: 10 — Project Templates
Authority: Mandatory

---

# Header

| Field | Value |
|---|---|
| ADR number | ADR-<NNN> |
| Title | <decision in one sentence> |
| Status | Proposed / Accepted / Deprecated / Superseded by ADR-<NNN> |
| Date | <YYYY-MM-DD> |
| Deciders | <names / roles> |
| Consulted | <names / roles> |
| Informed | <names / roles> |
| Tags | <domain: data, api, infra, security> |

*An ADR records one decision. If you are writing more than one decision, write more than one ADR.*

---

# 1. Context

*Describe the forces at play: technical, business, and organizational. Include constraints that will not change. The context must make the decision look reasonable to a reader who disagrees with the outcome.*

- Business driver: <why this matters now>
- Technical situation: <current state, problem, or opportunity>
- Constraints: <budget, timeline, team skills, regulatory, existing contracts>
- Assumptions: <what we believe to be true>

> Quality bar: a good context section can be read two years later and still explain why anyone cared.

---

# 2. Decision Drivers

*List the criteria the decision will be judged against, in priority order. These become the rows of the options table.*

1. <driver, e.g., time to market under 8 weeks>
2. <driver, e.g., operational burden for a team of 4>
3. <driver, e.g., data residency in EU>
4. <driver, e.g., reversible within one quarter>

---

# 3. Options Considered

*List every option seriously considered, including "do nothing" where applicable. Reject options are recorded, not deleted — a future reader will ask why the obvious alternative was skipped.*

| # | Option | Description | Pros | Cons | Cost / effort | Reversibility |
|---|---|---|---|---|---|---|
| A | <option> | <one line> | <2–3 bullets> | <2–3 bullets> | S / M / L | High / Medium / Low |
| B | <option> | <one line> | | | | |
| C | Do nothing | <consequence> | | | None | n/a |

---

# 4. Decision

**We will <decision statement>.**

*Write the decision as a single, unambiguous sentence in the present tense. Follow with the justification tied to the drivers.*

Justification:

- Driver 1: <how this option wins>
- Driver 2: <how this option wins>
- Trade-off accepted: <what we knowingly gave up>

Scope of this decision:

- Applies to: <systems, teams, time period>
- Does not apply to: <explicit exclusions>

---

# 5. Consequences

## 5.1 Positive

- <consequence>
- <consequence>

## 5.2 Negative

- <consequence we accept>
- <consequence we accept>

## 5.3 Neutral / Follow-up work

| Follow-up | Owner | Due |
|---|---|---|
| <e.g., build migration script> | <name> | <date> |

---

# 6. Compliance and Related Decisions

| Check | Result |
|---|---|
| Aligns with Engineering Constitution? | Yes / No — <if no, reference the approved exception> |
| Requires security review? | Yes / No — <link if yes> |
| Requires privacy review? | Yes / No — <link if yes> |
| Conflicts with any accepted ADR? | Yes / No — <list ADR numbers> |
| Supersedes any ADR? | Yes / No — <list ADR numbers> |

Related documents: <ADR links, RFC links, architecture doc section>

---

# 7. Review and Reversal Conditions

- Review date: <YYYY-MM-DD> (set to 6–12 months for high-impact decisions).
- Reopen this ADR if: <trigger, e.g., load exceeds 5k rps, vendor raises prices >20%>.
- Reversal procedure: write a new ADR that supersedes this one; do not edit the original decision text.

---

# 8. Sign-off

| Role | Name | Decision | Date |
|---|---|---|---|
| Decider | | Accept / Reject | |
| Reviewer (tech lead) | | Accept / Reject | |
| Reviewer (domain) | | Accept / Reject | |

---

# 9. Self-Check

- [ ] Exactly one decision recorded.
- [ ] Context explains forces, not just the solution.
- [ ] All seriously considered options appear in the table, including rejected ones.
- [ ] Decision statement is a single unambiguous sentence.
- [ ] Consequences include negatives, not only positives.
- [ ] Compliance checks filled in.
- [ ] Reversal condition and review date set.

---
END OF DOCUMENT
