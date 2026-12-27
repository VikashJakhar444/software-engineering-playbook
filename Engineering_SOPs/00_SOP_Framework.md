# SOP FRAMEWORK

Version: 1.0
Status: Official
Phase: 11 — Engineering SOPs
Authority: Mandatory

---

# 1. Purpose

This document defines what makes a good Standard Operating Procedure (SOP) in this organization, the anatomy every SOP in this folder follows, how SOPs are owned and reviewed, and the index of all SOPs. It is the contract for Phase 11.

An SOP is an executable instruction set for a recurring operational task. It is not a policy, not a design document, and not an explanation. If a senior engineer cannot execute it cold at 03:00 without asking a question, it is not ready.

---

# 2. What Makes a Good SOP

| Quality | Test |
|---|---|
| Executable | Steps are numbered, imperative, and ordered; a reader performs them in sequence without interpretation. |
| Verifiable | Every procedure ends with observable evidence of success — a command output, a metric, a green check. |
| Reversible | Rollback or escalation is defined; no SOP leaves the operator stranded on failure. |
| Specific | Exact commands, exact thresholds, exact names. No "as appropriate" or "if needed". |
| Bounded | Scope states when the SOP applies and when it does not. |
| Owned | One named owner accountable for keeping it current. |
| Fresh | Reviewed on a cadence and after every incident that revealed a gap. |

**Anti-patterns**

- SOPs that describe principles instead of steps.
- SOPs whose verification step is "confirm it looks right".
- SOPs with hidden prerequisites (assumed knowledge not listed).
- SOPs that assign work to "the team" instead of a role or name.
- SOPs never updated after the process changed — the most dangerous documents in the library.

---

# 3. Anatomy of an SOP

Every SOP in this folder contains these eight sections, in this order. Section names are fixed.

## 3.1 Purpose

Two to four sentences: what this SOP achieves and when it exists. Includes the harm it prevents.

## 3.2 Scope

- **Applies to:** systems, environments, change types covered.
- **Does not apply to:** explicit exclusions, with pointers to the correct SOP.

## 3.3 Roles

Format: `Role — responsibility`. Exactly one accountable owner per role. Small teams may combine roles, but the mapping must be stated at the start of execution.

## 3.4 Prerequisites

Everything that must be true before step 1: access, approvals, tools, data, freeze conditions. A missing prerequisite discovered mid-procedure is a defect in the SOP.

## 3.5 Procedure

Numbered steps. Requirements:

- Imperative verbs: "Run", "Verify", "Record", "Notify".
- Each step has an input and an observable output.
- Branches explicit: "If X, do Y. Otherwise, do Z."
- Commands shown in code blocks with placeholders in angle brackets.
- No step may depend on unstated context.

## 3.6 Verification

Evidence that the procedure succeeded. At least one concrete check: command output, metric threshold, dashboard state, or test result. "Feels better" is not verification.

## 3.7 Rollback / Escalation

What to do when the procedure fails or must be undone: rollback steps (or a pointer to `02_Rollback_SOP.md`), and the escalation ladder with contact method and time threshold.

## 3.8 Related Docs

Links to runbooks, templates, other SOPs, dashboards, and tickets. Broken links are review failures.

---

# 4. Review Cadence and Ownership

| Event | Required action | Owner |
|---|---|---|
| Scheduled review | Full read-through and accuracy check; update `Last reviewed` | SOP owner |
| Process or tooling change | Update affected steps within 5 working days of the change | Change author |
| Incident revealing a gap | Update within 2 working days of postmortem approval | Incident Commander |
| Owner role change | Reassign ownership within 5 working days | Engineering Manager |
| SOP unused for 12 months | Confirm relevance; retire or keep with a note | Engineering Manager |

**Standard review cadence:** every 6 months for SOPs covering production changes, data, security, and incident response; every 12 months for the remainder.

**Ownership rules**

- Every SOP names one accountable owner in its header or control table.
- Ownership transfers are recorded in the SOP change log.
- Orphaned SOPs are escalated to the Engineering Manager, who assigns an owner within 5 working days.

---

# 5. Authoring and Change Procedure

1. Copy the anatomy from section 3; do not invent new top-level section names.
2. Write the procedure first, then purpose and scope — the steps reveal what the document actually covers.
3. Fill every section. Use "Not applicable — <reason>" rather than deleting a heading.
4. Have a peer who has performed the task execute the SOP against a non-production target ("desk check").
5. Record the change in the SOP change log with date, author, and summary.
6. Increment the version: patch for typos, minor for step changes, major for scope or authority changes.
7. Announce material changes in the engineering channel.

---

# 6. Emergency Changes to an SOP

When an incident proves an SOP wrong:

1. The Incident Commander may author an immediate correction without the full review cycle.
2. The correction is marked `Status: Emergency amendment` with the incident ID.
3. Full review and sign-off complete within 10 working days, or the amendment is reverted.

---

# 7. Index of This Folder

| # | SOP | Trigger | Primary roles |
|---|---|---|---|
| 00 | SOP Framework | Always read first | Engineering Manager |
| 01 | Deployment | Any production deploy | Release Owner, Deployer |
| 02 | Rollback | Degradation after a change | Incident Commander, Deployer |
| 03 | Hotfix | Production defect needing expedited fix | On-call lead, Author |
| 04 | OnCall | Shift start/end, page received | On-call Engineer |
| 05 | Incident Communication | Any declared incident | Incident Commander, Comms lead |
| 06 | Access Request | Any access grant to systems/data | Requester, Approver, Owner |
| 07 | Secret Management & Rotation | Creating, rotating, or reacting to a leaked secret | Secret owner, Security |
| 08 | Production Data Change | Any write to production data | Change author, Approver |
| 09 | Third-Party Outage | Vendor or dependency unavailable | On-call Engineer, Vendor manager |
| 10 | Backup & Restore | Scheduled backup, restore test, restore event | Data owner, On-call |
| 11 | Environment Management | Creating, refreshing, destroying an environment | Team lead |
| 12 | Release Cut | Preparing a release candidate | Release Owner, QA lead |
| 13 | Branching & Merge | Any branch or pull request | All engineers |
| 14 | Dependency Upgrade | Updating any third-party dependency | Change author |
| 15 | License Compliance | Adding or reviewing a dependency license | Change author, Legal contact |
| 16 | User Data Request | Access, export, or deletion request from a user | Privacy owner, Support |
| 17 | Monitoring Alert Response | Any alert fires | On-call Engineer |
| 18 | Change Advisory | High-risk change submission | Change author, CAB |
| 19 | Knowledge Base Maintenance | Doc staleness or significant change | Doc owner, Engineering Manager |

---

# 8. Quality Gate Before Publishing an SOP

- [ ] All eight anatomy sections present with fixed names.
- [ ] Every step is imperative with an observable output.
- [ ] Commands are runnable with only placeholder substitution.
- [ ] Verification contains at least one objective check.
- [ ] Rollback and escalation defined with time thresholds.
- [ ] Roles have single accountable owners.
- [ ] Prerequisites listed completely.
- [ ] Peer desk-check completed by someone who performs the task.
- [ ] Change log and `Last reviewed` date updated.

---
END OF DOCUMENT
