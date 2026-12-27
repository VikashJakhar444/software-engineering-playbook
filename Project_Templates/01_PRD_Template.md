# PRODUCT REQUIREMENTS DOCUMENT (PRD) TEMPLATE

Version: 1.0
Status: Official
Phase: 10 — Project Templates
Authority: Mandatory

---

# 1. Document Control

| Field | Value |
|---|---|
| Product / Feature name | <name> |
| Version | 1.0 |
| Status | Draft / In Review / Approved |
| Author | <name> |
| Approvers | <Product>, <Engineering>, <Design> |
| Last updated | <YYYY-MM-DD> |
| Related PRD / RFC | <links> |

*Replace the table values. Status becomes "Approved" only when all three approvers have signed section 12.*

---

# 2. Overview

*Write three to five sentences a new stakeholder can read in thirty seconds: what is being built, for whom, and why now.*

<Overview paragraph>

| Field | Value |
|---|---|
| One-liner | <sentence> |
| Team | <team name> |
| Target release | <version or date> |
| Effort estimate | <S / M / L / XL> |
| Primary metric | <metric> |

---

# 3. Problem Statement

*State the problem as observed evidence, not as a solution. Include data: support tickets, funnel drop-off, churn interviews, uptime figures.*

> Quality bar: if the problem statement contains the words "we should build," rewrite it. The problem must be true with or without the proposed solution.

- Evidence 1: <data source, date, number>
- Evidence 2: <data source, date, number>
- Evidence 3: <qualitative quote or theme>

Cost of inaction: <what happens in two quarters if nothing is done>

---

# 4. Goals and Non-Goals

## 4.1 Goals

*Three to five goals. Each must be measurable and dated.*

| # | Goal | Metric | Target | By |
|---|---|---|---|---|
| G1 | <goal> | <metric> | <target> | <date> |
| G2 | | | | |

## 4.2 Non-Goals

*State explicitly what this project will not do. Non-goals prevent scope creep in review.*

- Non-goal: <item> — because <reason>
- Non-goal: <item> — because <reason>

---

# 5. Users and Jobs to Be Done

## 5.1 Personas

| Persona | Description | Frequency of use | Success looks like |
|---|---|---|---|
| <primary> | <role, context, constraints> | <daily / weekly> | <outcome> |
| <secondary> | | | |

## 5.2 Jobs to Be Done

- When <situation>, I want to <motivation>, so I can <expected outcome>.
- When <situation>, I want to <motivation>, so I can <expected outcome>.

---

# 6. User Stories and Acceptance Criteria

*Each story follows the format: As a <role>, I want <capability>, so that <benefit>. Acceptance criteria are Given/When/Then and must be independently testable.*

## Story 1: <title>

**As a** <role>, **I want** <capability>, **so that** <benefit>.

Acceptance criteria:

1. Given <precondition>, when <action>, then <observable result>.
2. Given <precondition>, when <action>, then <observable result>.
3. Given <precondition>, when <action>, then <observable result>.

Priority: Must / Should / Could

## Story 2: <title>

**As a** <role>, **I want** <capability>, **so that** <benefit>.

Acceptance criteria:

1. Given <precondition>, when <action>, then <observable result>.
2. Given <precondition>, when <action>, then <observable result>.

Priority: Must / Should / Could

---

# 7. Functional Requirements

*Summarize requirements here or link to the Requirements Spec (`02_Requirements_Spec_Template.md`). Every requirement must carry an ID for traceability.*

| ID | Requirement | Priority (MoSCoW) | Story | Notes |
|---|---|---|---|---|
| FR-001 | <requirement> | Must | Story 1 | |
| FR-002 | | Should | Story 2 | |
| FR-003 | | Could | | |

---

# 8. Non-Functional Requirements

| Category | Requirement | Target |
|---|---|---|
| Performance | <e.g., p95 API latency> | <value> |
| Availability | <uptime> | <value> |
| Scale | <users, events per second> | <value> |
| Security | <e.g., SOC 2, encryption> | <standard> |
| Accessibility | <WCAG level> | <level> |
| Compliance | <GDPR, HIPAA, PCI> | <scope> |

---

# 9. Success Metrics

*Define how success will be measured after launch, including the baseline. Include a guardrail metric that must not regress.*

| Metric | Baseline | Target | Measurement window | Guardrail? |
|---|---|---|---|---|
| <primary> | <value> | <value> | <30 / 60 / 90 days> | Yes/No |
| <secondary> | | | | |
| <guardrail> | | | | Must not regress |

Instrumentation plan: <analytics events, dashboards, owners>

---

# 10. Assumptions and Dependencies

## 10.1 Assumptions

- <assumption> — if false, <impact and fallback>
- <assumption> — if false, <impact and fallback>

## 10.2 Dependencies

| Dependency | Type (team / API / vendor / data) | Owner | Risk if delayed |
|---|---|---|---|
| <name> | | <owner> | |

---

# 11. Out of Scope and Open Questions

## 11.1 Out of Scope

*Distinct from non-goals: these are items deferred to a later phase with a planned revisit.*

- <item> — revisit in <phase / quarter>

## 11.2 Open Questions

| # | Question | Owner | Needed by | Status |
|---|---|---|---|---|
| Q1 | <question> | <name> | <date> | Open |

*No question may remain "Open" at approval. Resolve it, or convert it to a documented assumption.*

---

# 12. Approval

| Role | Name | Decision (Approve / Reject / Defer) | Date | Comment |
|---|---|---|---|---|
| Product | | | | |
| Engineering | | | | |
| Design | | | | |

---

# 13. Self-Check Before Submission

- [ ] Problem statement contains evidence, not solutions.
- [ ] Every goal has a metric, target, and date.
- [ ] Non-goals are stated.
- [ ] Every story has testable acceptance criteria.
- [ ] Every requirement has an ID and a MoSCoW priority.
- [ ] Guardrail metric defined.
- [ ] All open questions have owners and dates.
- [ ] No guidance comments remain in the document.

---
END OF DOCUMENT
