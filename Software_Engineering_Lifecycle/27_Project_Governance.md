# Chapter 27 — Project Governance

Version: 1.0
Status: Official
Phase: 2 — Software Engineering Lifecycle
Authority: Mandatory

---
## Objective

Define **who decides, who approves, who is accountable, and how control is maintained** across the project lifecycle — so that changes are deliberate, risks are owned, and no critical decision happens without a named owner.

---

# 1. Basic Information

- Project Name:
- Governance Owner:
- Approval Authority:
- Review Cadence:
- Effective Date:
- Last Reviewed:

---

# 2. Governance Principles

- Every decision has exactly one accountable owner.
- Authority is explicit, documented, and granted — never assumed.
- Approvals are recorded with date, context, and rationale.
- Escalation paths are defined before incidents occur.
- Governance enables speed; it does not replace judgment with bureaucracy.

---

# 3. Decision Rights

| Decision Type | Proposer | Reviewer | Approver |
|---|---|---|---|
| Architecture change | Engineer | Tech Lead | Architect |
| Technology adoption | Engineer | Tech Lead | Architect + Eng Manager |
| Scope change (minor) | PM | Tech Lead | PM |
| Scope change (major) | PM | Stakeholders | Sponsor |
| Security exception | Engineer | Security | CISO / Security Lead |
| Production incident (Sev-1) | On-call | Incident Commander | Incident Commander |
| Budget / vendor commitment | Manager | Finance | Sponsor |
| Release go/no-go | Release Owner | QA Lead | Product Owner |
| Data deletion / retention exception | Ops | Legal | Data Owner |

Rules:

- The approver may not be the sole proposer for high-risk decisions.
- Deputies are named for every approver role; absence never blocks Sev-1 response.
- Decisions exceeding authority escalate within one business day.

---

# 4. Governance Bodies

## 4.1 Architecture Review Board (ARB)

- Cadence: bi-weekly or ad-hoc for urgent changes.
- Membership: Architect (chair), Tech Leads, Security representative.
- Inputs: one-page decision brief (context, options, recommendation, risks).
- Outputs: approved / rejected / deferred with conditions; recorded as ADRs.

## 4.2 Change Advisory

- Scope: high-risk changes — schema migrations on production data, auth model changes, payment flows, infrastructure topology, dependency major upgrades.
- Inputs: risk classification, test evidence, rollback plan, communication plan.
- Output: approve / conditionally approve / reject; conditions tracked to closure.

## 4.3 Incident Review

- Cadence: within5 business days of any Sev-1/Sev-2.
- Output: postmortem with action items, owners, and dates.
- Action items are tracked like product work — visible, prioritized, audited monthly.

---

# 5. Roles & Accountability

- **Sponsor** — owns outcomes, budget, and final escalation.
- **Product Owner** — owns scope, priority, and acceptance.
- **Tech Lead** — owns technical correctness and delivery risk.
- **Architect** — owns structural integrity and cross-system coherence.
- **Security Lead** — owns security posture and exception decisions.
- **Engineering Manager** — owns capacity, process, and people.
- **On-call** — owns real-time response within declared authority.

Every role has a named primary and a named backup.

---

# 6. Change Control Process

1. Propose — written change request: what, why, impact, risk, rollback.
2. Classify — risk level (low / medium / high / critical) using the risk matrix.
3. Review — appropriate body per classification.
4. Approve — recorded approval with conditions if any.
5. Implement — per approved plan; deviations require re-approval.
6. Verify — post-change verification evidence attached.
7. Record — decision and outcome archived (ADR, ticket, or change log).

Emergency path: Sev-1 changes may proceed with verbal approval from the incident commander, followed by written record within24 hours.

---

# 7. Risk Governance

- Risks maintain an owner, a severity, a mitigation, and a review date.
- High risks are reviewed weekly until closed or downgraded.
- Accepted risks are explicitly accepted by the approver — silence is not acceptance.
- Risk register is part of every steering review.

---

# 8. Compliance & Audit

- Evidence is produced as a by-product of work, not as a scramble before audits.
- Access reviews quarterly; privileged access monthly.
- Retention: approvals, change records, and incident reports retained per policy.
- Audit findings get an owner, a due date, and verification of closure.

---

# 9. Reporting Cadence

| Report | Audience | Frequency |
|---|---|---|
| Delivery status | Sponsor, stakeholders | Weekly |
| Risk & issue register | Steering | Bi-weekly |
| Quality metrics (defects, coverage, incidents) | Engineering | Monthly |
| Governance effectiveness review | All approvers | Quarterly |

---

# 10. Governance Health Check

Governance is working when:

- Decisions are made at the right level without escalation queues.
- No critical change ships without recorded approval.
- Incident action items close on time.
- Audits find evidence already in place.
- Engineers can state who approves what in under one minute.

Governance is failing when:

- Approvals are rubber-stamped without review.
- Decisions are made in chat with no record.
- The same risks recur because action items were never closed.
- Every decision escalates to one person, creating a bottleneck.

---

# 11. Improvement

- Review governance itself quarterly: which gates slowed work without reducing risk? Remove them.
- Measure: lead time for approvals, % changes with complete records, action item closure rate.
- Adjust authority thresholds as the team matures — tighten for new domains, loosen for proven ones.

---

# Deliverables

- Governance charter with decision-rights table
- Named roles with backups
- Change control procedure with emergency path
- Risk register template
- Review cadence calendar
- Audit evidence checklist

---

END OF DOCUMENT
