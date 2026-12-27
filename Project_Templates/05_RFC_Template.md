# REQUEST FOR COMMENTS (RFC) TEMPLATE

Version: 1.0
Status: Official
Phase: 10 — Project Templates
Authority: Mandatory

---

# Header

| Field | Value |
|---|---|
| RFC number | RFC-<NNN> |
| Title | <what is being proposed> |
| Status | Draft / Under review / Approved / Withdrawn |
| Author(s) | <names> |
| Reviewers | <list of required reviewers> |
| Comment period | <start date> to <end date> (minimum 5 working days) |
| Related docs | PRD, ADR, Tech Spec links |

---

# 1. Summary

*Two to three sentences. Assume the reader will decide in thirty seconds whether to read further. State what changes, for whom, and the expected outcome.*

<Summary paragraph>

---

# 2. Motivation

*Explain the problem this RFC solves. Include evidence: metrics, incident history, user complaints, or cost figures. If the problem is not real, the RFC should not proceed.*

- Problem: <statement>
- Evidence: <data>
- Cost of inaction: <what happens if we do nothing>
- Why now: <deadline, event, or threshold that makes this timely>

---

# 3. Detailed Design

## 3.1 Overview

*Describe the shape of the solution before the details. One paragraph plus a diagram if the system has moving parts.*

```mermaid
graph LR
  A["Component A"] --> B["Component B"]
  B --> C["Data store"]
```

## 3.2 Components and Interfaces

| Component | Responsibility | Interface | Owner after merge |
|---|---|---|---|
| <name> | <responsibility> | <API / event / CLI> | <team> |

## 3.3 Data Model Changes

*New tables, columns, schemas, or migrations. State backward compatibility explicitly.*

- Additions: <list>
- Modifications: <list>
- Deprecations: <list>
- Backward compatible: Yes / No — <justification>

## 3.4 API Changes

| Method | Path | Change | Backward compatible | Deprecation plan |
|---|---|---|---|---|
| POST | /v1/... | <add / modify / remove> | Yes / No | <plan or n/a> |

*Include request and response examples for any new or changed contract.*

```json
{
  "example": "request payload"
}
```

## 3.5 Failure Modes and Edge Cases

| Failure mode | Behaviour | User-visible effect |
|---|---|---|
| <e.g., upstream timeout> | <retry / fail fast / degrade> | <what the user sees> |
| <e.g., partial write> | <compensation / rollback> | |

## 3.6 Security and Privacy

- Authentication / authorization changes: <summary>
- New data collected or stored: <list, with classification>
- Threats considered: <link to threat model or checklist>
- Privacy impact: <none / assessment link>

## 3.7 Rollout Plan

*Describe how this reaches users safely, in stages, with a stop condition at each stage.*

| Stage | Audience | Duration | Success criteria | Abort trigger |
|---|---|---|---|---|
| 1 | Internal | <days> | <criteria> | <trigger> |
| 2 | 5% of users | <days> | <criteria> | <trigger> |
| 3 | 100% | — | <criteria> | <trigger> |

Feature flag: <name, default off/on>
Rollback method: <link to Rollback SOP or specific steps>

## 3.8 Alternatives Considered

| Alternative | Why rejected |
|---|---|
| <option> | <reason> |
| Do nothing | <reason> |

---

# 4. Unresolved Questions

| # | Question | Owner | Needed by | Status |
|---|---|---|---|---|
| Q1 | <question> | <name> | <date> | Open |

*Open questions block approval. Resolve or convert to an assumption before the comment period closes.*

---

# 5. Impact and Effort

| Area | Impact |
|---|---|
| Teams affected | <list> |
| Effort estimate | <person-weeks> |
| Dependencies | <list> |
| Operational burden | <new services, dashboards, alerts, runbooks> |
| Documentation to update | <list> |

---

# 6. Sign-off

*Approval requires all reviewers below. A reviewer who does not respond by the end of the comment period is escalated to their lead — silence is not consent.*

| Reviewer / Team | Name | Decision (Approve / Approve with comments / Reject) | Date | Comment |
|---|---|---|---|---|
| Engineering | | | | |
| Security | | | | |
| Data / Privacy | | | | |
| Operations / SRE | | | | |
| Product | | | | |

---

# 7. Self-Check Before Opening for Comment

- [ ] Summary readable in thirty seconds.
- [ ] Motivation includes evidence.
- [ ] Data model and API changes state backward compatibility.
- [ ] Failure modes covered.
- [ ] Security and privacy sections filled.
- [ ] Rollout has stages, success criteria, and abort triggers.
- [ ] Comment period is at least five working days.
- [ ] Required reviewers named.

---
END OF DOCUMENT
