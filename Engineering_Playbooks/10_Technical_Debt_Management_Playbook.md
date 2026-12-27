# TECHNICAL DEBT MANAGEMENT PLAYBOOK

Version: 1.0
Status: Official
Phase: 4 — Engineering Playbooks
Authority: Mandatory

---

# 1. Trigger

A debt item is identified (any engineer, any time), or the scheduled debt review runs (default: monthly at sprint planning).

---

# 2. What Counts as Technical Debt

Debt is a deliberate or accidental shortcut in code, infrastructure, or process that increases the cost of future change. It is debt only when it has a **repayment cost** and an **interest cost** (ongoing drag).

**Is debt:** missing tests blocking safe change, duplicated logic that must be fixed in N places, a manual deploy step that takes 2 hours, an abandoned library, a documented workaround that will silently break.

**Is not debt:** a style preference, a hypothetical future need, a bug (that is Playbook 02), an architectural disagreement (that is a Phase 5 decision).

---

# 3. Interest Analogy

| Debt concept | Engineering reality | Measure |
|---|---|---|
| Principal | One-time cost to fix | Person-days estimate |
| Interest | Recurring cost paid while debt exists | Hours/week wasted, bug rate attributable, review delay, on-call pages |
| Interest rate | How fast interest grows | Rising with each new feature that touches the area |
| Credit score | Team's confidence in changing the area | "Would you deploy a risky change here on a Friday?" |

**Rule of thumb:** debt with interest < 1 hour/week and no bug history may sit in the register indefinitely. Debt with interest > 4 hours/week, or that has caused an incident, is repaid within the current quarter regardless of feature pressure.

---

# 4. Identifying Debt

Sources, in order of reliability:

1. **Measured:** cycle-time data showing the same files repeatedly slow PRs; incident postmortems naming structural causes; flaky-test counts; pages attributable to old code.
2. **Observed in work:** an engineer logs 2+ hours of unplanned work caused by an old shortcut during a feature.
3. **Stated:** anyone may propose debt with a one-line cost statement.
4. **Audited:** quarterly review of the codebase against a short checklist (test coverage of critical paths, dependency freshness, TODO/ FIXME count older than 90 days, build time, deploy time).

**Not identified by:** "this file is 1,000 lines" alone. Size without measured interest is a smell, not a debt entry.

---

# 5. Debt Register

One register (issue tracker project or spreadsheet) with these fields:

| Field | Content |
|---|---|
| ID | DEBT-NNN |
| Title | Short, specific ("OrderService re-fetches inventory per line item") |
| Area / repo / path | Where it lives |
| Type | Code / test / infrastructure / process / dependency / docs |
| Principal | Estimate in person-days (S=0.5, M=2, L=5, XL=10+, or explicit days) |
| Interest | Hours per week currently lost, or "N incidents in last quarter" |
| Interest trend | Rising / stable / falling |
| Blast radius | Which features/services are affected |
| Proposed by / date | Origin |
| Owner | Person accountable for scheduling repayment (not necessarily doing it) |
| Status | Proposed / Accepted / Scheduled / In progress / Repaid / Accepted-as-risk |
| Decision | Link to the repayment decision or the acceptance justification |

**Entry criteria:** a concrete interest statement. "This is messy" is rejected; "every change to this file requires updating 3 copies; 4 of the last 8 bugs were divergence between copies" is accepted.

---

# 6. Prioritization

Score each Accepted item on two axes, each 1–5:

- **Interest score:** 1 = <1 hr/week; 3 = 1–4 hrs/week or one incident/year; 5 = >4 hrs/week or an incident in the last quarter.
- **Principal score (inverse):** 1 = XL (>10 days); 3 = M–L (2–5 days); 5 = S (≤0.5 days).

**Priority = Interest × (6 − Principal)** — fast, high-interest items rise.

Scheduling rules:
1. **Top of the list gets a slot every sprint.** Default allocation: 15% of sprint capacity for debt repayment. Raise to 30% for one quarter when the register's aggregate interest exceeds 20 hours/week across the team.
2. **Incident-caused debt** jumps the queue to the next sprint automatically.
3. **Debt with no owner after 2 review cycles** is either assigned or closed as Accepted-as-risk. The register does not accumulate orphans.
4. **Quarterly rebalance:** re-score interest. Items whose interest fell to 1 may be deferred; items rising to 5 are pulled forward.

---

# 7. Repayment Procedure

1. Create a ticket linked to DEBT-NNN with the principal estimate.
2. Write the "after" state: what will be true when repaid (e.g., "single source of truth for inventory rules; one test suite").
3. If principal > 3 days, split into PRs each independently shippable (Playbook 05 rules apply: behavior-identical refactors, tests first where missing).
4. Implement with regression protection. Repayment never ships untested.
5. Close the DEBT item with: link to PRs, measured interest before/after (re-measure at the next monthly review).
6. If repayment revealed the estimate was wrong by > 2×, record the actual and adjust future estimating.

**Partial repayment** is allowed only if it measurably reduces interest (e.g., covers the top 2 of 5 divergence points). Record what remains.

---

# 8. Preventing New Debt

- **Debt is allowed with a ticket.** A shortcut taken without a register entry is a violation, not debt. PR template includes: "New debt introduced? Link to DEBT item or write 'none'."
- **Review gate:** reviewers ask "is this a shortcut, and is it registered?" on PRs that skip tests, add `TODO` without an ID, or duplicate existing logic.
- **TODO/FIXME policy:** must contain a ticket ID (`TODO(DEBT-104)`). Bare `TODO`s fail lint.
- **Definition of Done** (Playbook 01) blocks Done on unregistered shortcuts.
- **Time-boxed spikes:** exploration code gets a `spike/` branch, a 2-day limit, and a forced decision (adopt with tests, or delete). Spike code never merges to main as-is.
- **Process debt** (manual steps, tribal knowledge) is registered with the same fields; principal may be a tool or script build.

---

# 9. Accepted-as-Risk

An item may be marked Accepted-as-risk when repayment cost clearly exceeds interest over the item's expected lifetime (e.g., debt in a service scheduled for sunset). Requirements:

1. Written justification with the numbers.
2. Engineering Lead approval.
3. Expiry: the item re-enters Proposed automatically at the stated date or when the service's sunset slips.
4. Sunset-linked debt dies when the service is archived; the register entry closes with a note.

---

# 10. Escalation

| Condition | Escalate to | Time |
|---|---|---|
| Debt caused an incident | Postmortem action item; register entry becomes P0 in next sprint | Immediate |
| Sprint capacity never includes the 15% debt slot for 2 consecutive sprints | Engineering Lead reviews priority allocation | End of 2nd sprint |
| Estimate vs actual differs > 2× twice for the same area | Re-audit that area's principal estimates | Next review |
| Dispute over what counts as debt | Engineering Lead decides with the interest statement as evidence | 1 business day |

---

# 11. Verification

- Register reviewed monthly; every Accepted item has an owner and a status date within 30 days.
- Debt tickets closed with before/after interest measurement.
- PR template's debt question answered on every merged PR.
- Quarterly: total interest hours trend reported (target: flat or falling while shipping continues).

---
END OF DOCUMENT
