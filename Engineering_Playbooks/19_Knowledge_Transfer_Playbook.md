# KNOWLEDGE TRANSFER PLAYBOOK

Version: 1.0
Status: Official
Phase: 4 — Engineering Playbooks
Authority: Mandatory

---

# Purpose

Move critical knowledge from one person's head to the team's shared, durable assets — before departures, role changes, or single points of failure become incidents.

Undocumented knowledge held by one person is an outage waiting to happen. This playbook defines when transfer is required, what artifacts it produces, and how completion is verified.

---

# 1. Triggers (Transfer Is Mandatory)

- A team member is leaving, rotating off a system, or changing roles.
- A system has exactly one person who can operate or modify it (bus factor =1).
- Before a major migration where the original author will not implement it.
- After an incident that only one person could diagnose.
- Before a planned long absence (leave, sabbatical).

Any engineer may declare a bus-factor risk; the tech lead must schedule the transfer within two weeks.

---

# 2. Roles

- **Source** — the person holding the knowledge (must prepare and teach).
- **Receivers** — at least TWO people (never a single successor).
- **Facilitator** — tech lead or manager; owns schedule and verification.
- **Reviewer** — verifies the receiver can perform independently.

---

# 3. Transfer Artifacts (All Required)

1. **System overview doc** — purpose, architecture diagram, key dependencies, data flows, external integrations, environments.
2. **Runbook** — start/stop/deploy, common failures, diagnostic paths, escalation contacts.
3. **Decision log** — why the system looks this way: ADRs or a decisions section with context and rejected alternatives.
4. **Glossary** — domain terms, internal codenames, legacy naming traps.
5. **Access map** — where credentials live, who owns which accounts, rotation process (secrets themselves are never written down).
6. **Open issues list** — known bugs, hacks, workarounds, and their history.
7. **Code walkthrough recording or session notes** — module-by-module tour of the non-obvious parts.

---

# 4. Transfer Procedure

## Phase1 — Prepare (Source,1–2 days)

- Inventory what you know: systems, procedures, decisions, contacts, intuitions.
- Write the artifacts above. Prefer updating existing docs over creating parallel ones.
- List the top10 questions a newcomer would ask; write answers.

## Phase 2 — Shadow (1 week)

- Receivers observe the source doing real tasks: deploys, triage, feature work.
- Source narrates reasoning aloud — the WHY, not just the clicks.
- Receivers take notes and correct the artifacts live.

## Phase 3 — Reverse Shadow (1 week)

- Receivers perform tasks; source watches and only intervenes when stuck.
- Every intervention becomes a doc update the same day.

## Phase 4 — Independent Operation (1 week)

- Receivers operate alone for real tasks (non-critical first, then critical).
- Source is on standby but unreachable by default — receivers must use the docs.

## Phase 5 — Verification (Facilitator + Reviewer)

- Receivers pass the competency check (Section5).
- Source signs off; reviewer confirms.
- Artifacts committed to the repository, not personal notes.

Total duration:2–4 weeks for critical systems; compress to3 days for low-risk with facilitator approval.

---

# 5. Competency Verification

The receiver must demonstrate, without the source present:

- Explain the system's purpose, architecture, and data flow.
- Deploy a change end-to-end.
- Diagnose and resolve a seeded failure (use a real historical incident as the scenario).
- Locate credentials and perform a rotation.
- Identify the rollback path and execute it.
- Answer the top10 questions from the artifact set.

Pass = all demonstrated. Fail = targeted gap closure, then re-test. No pass by assertion.

---

# 6. Knowledge Capture Standards

- Docs live in the repository beside the code (or the designated wiki with an owner).
- Every doc has an owner and a review date.
- Record the reasoning, not just the decision — future maintainers face the same trade-offs.
- Prefer diagrams for structure, prose for rationale, checklists for procedures.
- Screenshots of dashboards and alert views for diagnostic paths.

---

# 7. Departure Checklist (for leavers)

- [ ] Artifacts written and committed
- [ ] Shadow + reverse shadow completed
- [ ] Competency verification passed by receivers
- [ ] Access inventory handed to manager (accounts to revoke or transfer)
- [ ] Active work documented: status, next steps, hidden context
- [ ] Contacts list: external vendors, on-call partners, stakeholders
- [ ] Calendar of recurring responsibilities transferred

Last working day is the deadline. The manager blocks the exit interview on verification completion.

---

# 8. Ongoing Maintenance

- Receivers become the doc owners.
- Update docs in the same PR as any system change (documentation is part of done).
- Quarterly: run one "cold read" — an engineer unfamiliar with the system follows the runbook to complete a task; friction becomes a doc fix.

---

# 9. Verification

Transfer is complete when:

- Two+ receivers operate independently (proven by competency check).
- All seven artifacts exist in version control with owners.
- The source can take two weeks off without a single message (the real test).
- A historical incident is diagnosable from the docs alone.

---

# 10. Escalation

- Artifacts incomplete one week before departure → Engineering Manager.
- Receivers fail competency twice → treat as bus-factor risk; assign additional receivers or slow the departure plan for critical systems.
- System with no willing receiver → leadership decision: invest, replace, or formally accept the risk with a dated remediation plan.

---

END OF DOCUMENT
