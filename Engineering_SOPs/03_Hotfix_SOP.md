# HOTFIX SOP

Version: 1.0
Status: Official
Phase: 11 — Engineering SOPs
Authority: Mandatory

---

# 1. Purpose

To deliver a production defect fix through an expedited but still controlled path, without bypassing review, testing, or rollback readiness. This SOP trades ceremony for speed while keeping the minimum controls that prevent a hotfix from causing a second incident.

---

# 2. Scope

**Applies to:** fixes for Severity 1 and Severity 2 production defects where the normal release cadence is too slow.

**Does not apply to:** new features, refactors, performance work, or "while we're in there" changes. Scope creep during a hotfix is prohibited — additional work becomes a normal follow-up ticket.

---

# 3. Roles

- **On-call Lead** — declares hotfix eligibility; serves as second approver when a second code reviewer is not available; coordinates timing.
- **Author** — writes the fix and its test; states rollback plan.
- **Reviewer** — performs expedited code review (see approval rules in section 5.3).
- **Deployer** — executes deploy per `01_Deployment_SOP.md`.
- **Communicator** — posts updates per `05_Incident_Communication_SOP.md` when an incident is open.

---

# 4. Prerequisites

- [ ] Defect confirmed in production with reproduction steps or evidence (logs, error, ticket).
- [ ] Severity classified: S1 or S2 (definitions in Test Plan template section 9, or team severity matrix).
- [ ] Eligibility confirmed by On-call Lead: this is a defect fix, not a feature.
- [ ] Normal release path assessed and rejected as too slow (state why in the ticket).
- [ ] Rollback plan stated in the ticket: how to revert if the hotfix misbehaves.
- [ ] CI available (fast-track pipeline if configured).
- [ ] Change window: hotfixes are permitted outside normal windows when severity justifies it; record the exception.

---

# 5. Procedure

## 5.1 Branch and scope

1. Create a branch from the current production tag or the production branch HEAD — never from a dev branch with unrelated work in flight.
   - Naming: `hotfix/<ticket-id>-<slug>` (see `13_Branching_&_Merge_SOP.md`).
2. Identify the exact production version: `<version / tag / SHA>` — record it in the ticket.
3. Make the smallest change that fixes the defect. No formatting, no renames, no opportunistic cleanup.
4. Add or update a test that fails without the fix and passes with it. If a regression test is impossible in the time available, state why and create a follow-up ticket before merge.

## 5.2 Verification before review

1. Run the focused test suite locally:
   - Command: `<test command>`
   - Expected: new test passes; no regressions in the focused suite.
2. Run lint and type checks:
   - Command: `<lint / typecheck command>`
   - Expected: zero errors.
3. If the fix touches multiple services, run the affected integration tests:
   - Command: `<integration test command>`
   - Expected: pass.

## 5.3 Expedited review and approval

**Approval rule:** merge requires **two approvals**, OR **one approval plus explicit approval from the On-call Lead** recorded in the pull request when a second reviewer cannot be reached within 15 minutes.

1. Request review from the code owner of the touched area.
2. If no second reviewer responds within 15 minutes, request On-call Lead approval explicitly in the PR: "Second approval waived per Hotfix SOP — approved by <name>."
3. Reviewers check, at minimum:
   - The change fixes the stated defect and nothing else.
   - The test proves the fix.
   - No secrets, logs of sensitive data, or debug code included.
   - Rollback is feasible (stated in PR).
4. Record the approval basis (two approvals / one + on-call lead) in the PR description.

## 5.4 Fast-track CI

1. Push the branch; trigger the fast-track pipeline (target duration: under 15 minutes).
2. Required gates that must pass (these are never waived): unit tests, lint/typecheck, SAST/dependency scan, build.
3. Waivable gates (record each waiver in the PR): full E2E suite, performance tests, coverage threshold — each waiver needs On-call Lead acknowledgement.
4. If fast-track CI fails on a required gate: fix and rerun. Do not bypass.

## 5.5 Deploy

1. Merge the pull request (squash merge per branching policy).
2. Deploy per `01_Deployment_SOP.md`, including staged rollout, smoke tests, and watch window.
3. For S1 with active incident: shorten canary watch to a minimum of 10 minutes with the Incident Commander's approval; do not skip smoke tests.
4. Record in the deploy log: "Hotfix deploy — ticket <ID>, from <version> to <version>."

## 5.6 Confirm fix in production

1. Verify the original defect no longer reproduces: run the reproduction steps or query the error metric.
   - Expected: error signature absent; affected metric returns to baseline.
2. Watch for 30 minutes (S1: until incident resolved plus 30 minutes).
3. Post confirmation in the incident channel or ticket: "Fix verified in production at <time> — <evidence>."

---

# 6. Verification

- [ ] Branch created from production tag/HEAD; scope limited to the defect.
- [ ] Regression test added (or follow-up ticket created with reason).
- [ ] Required CI gates green; any waivers recorded with approver.
- [ ] Approval basis recorded: two approvals, or one + On-call Lead.
- [ ] Deploy followed staged procedure with smoke tests.
- [ ] Original defect verified fixed with evidence.
- [ ] Watch window completed without new alerts.

---

# 7. Rollback / Escalation

- **If the hotfix makes things worse:** execute `02_Rollback_SOP.md` immediately; do not attempt a second hotfix under the same time pressure until the first is rolled back.
- **If review cannot be obtained within 30 minutes:** escalate to Engineering Manager for a decision — never merge unreviewed.
- **If CI infrastructure is down:** On-call Lead may approve deploy of a locally verified build; this exception requires Engineering Manager notification and a follow-up ticket to run full CI retroactively.
- **If the defect turns out to be larger than a hotfix:** stop, declare an incident if not already declared, and revert to the normal path with Incident Commander oversight.

---

# 8. Follow-Up (mandatory within 2 working days)

- [ ] Ticket updated with: root cause summary, fix reference, deployment evidence.
- [ ] Follow-up tickets created for: skipped tests, waived gates, deferred cleanup, monitoring gaps.
- [ ] Postmortem initiated if the defect meets severity criteria (`09_Postmortem_Template.md`).
- [ ] Normal-branch sync verified: hotfix content present in `main` (no divergence).
- [ ] Release notes entry added for the hotfix version.

---

# 9. Related Docs

- `01_Deployment_SOP.md` · `02_Rollback_SOP.md` · `12_Release_Cut_SOP.md`
- `13_Branching_&_Merge_SOP.md` — branch and merge rules
- `05_Incident_Communication_SOP.md` — messaging during active incidents
- Ticket template for hotfixes: `<link>`

---
END OF DOCUMENT
