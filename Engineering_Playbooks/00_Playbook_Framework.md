# PLAYBOOK FRAMEWORK

Version: 1.0
Status: Official
Phase: 4 — Engineering Playbooks
Authority: Mandatory

---

# 1. Purpose

This document defines what a playbook is in this organization, how it differs from other governance documents, when a playbook must be written, and the anatomy every playbook in this folder follows. It is the index and the contract for all Engineering Playbooks.

---

# 2. Document Hierarchy

Three document tiers govern engineering work. They do not overlap; each answers a different question.

| Document | Answers | Changes when | Example |
|---|---|---|---|
| Constitution | What is always true regardless of circumstance? | Rarely; requires Architecture Board approval | "All production data is encrypted at rest" |
| Blueprint | What does a specific system look like and why? | When the system's design materially changes | Service topology, data model diagrams |
| Playbook | How do we execute a repeatable process under defined conditions? | When the process itself changes | Incident response, release, code review |

**Rule:** If you find yourself writing "always" or "never" in a playbook, you are writing a constitution rule. Move it. If you find yourself documenting a single system's internals, you are writing a blueprint section.

---

# 3. When a Playbook Is Required

A playbook is mandatory when all four conditions hold:

1. The work recurs at least monthly.
2. More than one person performs it.
3. Failure to follow a defined sequence causes measurable harm (incident, data loss, compliance breach, rework).
4. A correct execution can be verified by an observer or automated check.

If any condition fails, use a checklist or a runbook entry instead. Do not create a playbook for one-off work.

**Anti-patterns:**
- Playbooks that restate constitution rules.
- Playbooks for decisions (those belong in Decision Frameworks, Phase 5).
- Playbooks whose only verification step is "reviewer feels good about it."

---

# 4. Playbook Anatomy

Every playbook in this folder contains these five components, in this order.

## 4.1 Trigger

The condition that activates the playbook. A trigger is a concrete event, not a mood.

- Bad trigger: "when code quality feels low."
- Good trigger: "a pull request touches code owned by another team," "a P1 incident is declared," "a release branch is cut."

## 4.2 Roles

The named roles required to execute. Each role has exactly one accountable owner. Use the format `Role — responsibility`.

- Incident Commander — owns the incident timeline and declares resolution.
- Release Owner — owns the go/no-go decision on a release.
- Reviewer — owns approve/reject on a pull request.

Roles may be held by different people or, in small teams, by one person holding multiple roles. The mapping must be recorded before execution starts.

## 4.3 Procedure

The ordered steps. Requirements for procedures:

- Numbered, sequential, imperative verbs ("Run", "Verify", "Record").
- Each step has an input and an observable output.
- Branches are explicit: "If X, do Y. Otherwise, do Z."
- Target length: a senior engineer executes it cold in under 30 minutes for routine playbooks; incident and migration playbooks may run longer but must have clear checkpoints.

## 4.4 Verification

The evidence that execution succeeded. Every playbook ends with at least one of:

- An automated check (test suite green, CI gate passed, query returns expected rows).
- A recorded artifact (signed release checklist, incident report link, migration log entry).
- A second-person confirmation recorded in the system of record.

"Team believes it worked" is never verification.

## 4.5 Escalation

What to do when the procedure cannot complete. Define:

- The condition that triggers escalation (time threshold, error class, scope threshold).
- The person or channel escalated to.
- The maximum time before escalation is mandatory, not optional.

---

# 5. Lifecycle of a Playbook

1. **Draft** — Author writes against this anatomy. Status: Draft.
2. **Review** — At least one engineer outside the author's immediate team reads and executes the procedure on a dry run. Status: Reviewed.
3. **Ratify** — Engineering Lead signs off. Status: Official. Effective date recorded.
4. **Execute** — Used as written. Deviations are logged in the playbook's deviation section or in the incident/PR record.
5. **Revise** — Any execution that required deviation or revealed a defect triggers a revision within 10 business days. Version increments.
6. **Retire** — When the triggering condition for the playbook disappears (product sunset, tool decommission), the playbook is archived with a retirement note.

---

# 6. Writing Standards

- English, imperative voice, present tense.
- Short declarative sentences. One idea per sentence.
- Tables for anything with three or more comparable attributes.
- No adjectives that cannot be measured ("robust", "fast", "comprehensive").
- Every threshold is a number with a unit ("under 15 minutes", "p95 latency < 400 ms").
- Every reference to another document uses a relative link.
- File naming: `NN_Name_Playbook.md`, zero-padded, `&` where the process genuinely involves two named things.

---

# 7. Index of Playbooks in This Folder

| # | Playbook | Primary Trigger |
|---|---|---|
| 01 | Feature Delivery | New work accepted into a sprint or milestone |
| 02 | Bug Triage & Fix | Bug reported or discovered |
| 03 | Incident Response | Production degradation or outage declared |
| 04 | Code Review | Pull request opened |
| 05 | Refactoring | Structural debt blocks safe change |
| 06 | Migration | Schema, framework, or platform change required |
| 07 | Release Management | Release window opens or on-demand release requested |
| 08 | Performance Optimization | Budget breach or performance complaint with evidence |
| 09 | Security Audit | Scheduled audit or pre-compliance gate |
| 10 | Technical Debt Management | Debt item entered or reviewed |
| 11 | Developer Onboarding | New engineer starts |
| 12 | Design to Development | Design marked ready for build |
| 13 | API Design | New or changed public/internal API proposed |
| 14 | Data Migration & Backfill | Historical or cross-store data move required |
| 15 | Regression Testing | Release candidate assembled |
| 16 | Rollback & Hotfix | Production defect blocks users |
| 17 | Monitoring & Alerting | New service deployed or alert fatigue reported |
| 18 | Retrospective | Sprint or incident closure reached |
| 19 | Knowledge Transfer | Ownership change, departure, or cross-team dependency created |

---

# 8. Relationship to Decision Frameworks

Playbooks execute; frameworks decide. If a team asks "should we build this feature at all," that is Phase 5 — Decision Frameworks. If the team has decided and asks "what is the sequence to ship it safely," that is Phase 4 — Engineering Playbooks.

A playbook may open with a decision gate that references a framework (for example, the Migration Playbook may require a Build-vs-Buy decision record before starting). The framework produces a decision record; the playbook consumes it.

---

# 9. Compliance

- Following a playbook is mandatory once it reaches Official status.
- Deviating from a playbook requires a written justification in the associated PR, incident record, or release record.
- Repeated deviation (three or more occurrences in a quarter) triggers a playbook revision, not a culture of informal exception.
- Audit evidence for any playbook execution is the artifact named in its Verification section.

---

# 10. Revision History

| Version | Date | Author | Change |
|---|---|---|---|
| 1.0 | Current | Engineering Leadership | Initial ratification of playbook framework and index |

---
END OF DOCUMENT
