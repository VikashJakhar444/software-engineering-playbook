# FEATURE DELIVERY PLAYBOOK

Version: 1.0
Status: Official
Phase: 4 — Engineering Playbooks
Authority: Mandatory

---

# 1. Trigger

A feature has been prioritized into a sprint, milestone, or release window and has an accepted ticket with a defined outcome. This playbook runs from intake to release. It does not cover prioritization (see Decision Frameworks 14) or incident-driven work (see Playbook 03).

---

# 2. Roles

- **Product Owner** — defines the outcome, accepts scope changes, owns exit criteria for Design and Release.
- **Tech Lead** — owns technical design, decomposition, and build-stage exit criteria.
- **Implementer** — writes and tests code.
- **Reviewer** — approves pull requests (see Playbook 04).
- **QA Engineer** — owns test strategy and Release-candidate verification. May be the Implementer in small teams.
- **Release Owner** — owns go/no-go (see Playbook 07).

---

# 3. Stages and Entry/Exit Criteria

## 3.1 Intake

**Entry criteria:**
- Ticket exists with: problem statement, target user, success metric, out-of-scope list.
- Success metric is a number ("reduce checkout abandonment by 5%", not "improve checkout").

**Procedure:**
1. Product Owner confirms the ticket answers "why now" and "how measured."
2. Tech Lead confirms the ticket is not a solution in disguise (if it says "add a Redis cache," rewrite it as the problem first).
3. Estimate rough size (S/M/L/XL). XL must be split before acceptance.

**Exit criteria:**
- Ticket accepted with estimate ≤ L or split into ≤ 5 sub-tickets.
- Success metric recorded in the ticket.

## 3.2 Design

**Entry criteria:**
- Intake exit met.

**Procedure:**
1. Tech Lead writes a short design note (see template below) covering: data model changes, API surface, failure modes, migration needs.
2. If UI is involved, design handoff runs per Playbook 12.
3. If a new or changed API is involved, design review runs per Playbook 13.
4. Design reviewed by at least one engineer not on the feature team.

**Design note template (max one page):**
```
Context: <what exists today>
Change: <what we are adding/altering>
Data: <schema or contract changes, with migration plan>
Failures: <top 3 failure modes and handling>
Rollout: <feature flag? staged? hard cut?>
Test: <what proves the success metric>
```

**Exit criteria:**
- Design note merged into the ticket or docs folder.
- No open questions tagged `blocker`.
- Migration or rollback plan present if data or contract changes.

## 3.3 Build

**Entry criteria:**
- Design exit met.

**Procedure:**
1. Break work into pull requests, each independently mergeable and testable. Target: no PR exceeds 400 changed lines excluding generated files and snapshots.
2. Implement behind a feature flag if the change is not immediately reversible by deploy rollback.
3. Write unit tests alongside code, not after.
4. Update the ticket with progress at least every two business days of no-merge.

**Exit criteria:**
- All sub-PRs merged to the main branch.
- CI green on main.
- Feature flag state documented (on for internal, off for prod, etc.).
- No `TODO` referencing this ticket remains unaddressed or explicitly deferred in the ticket.

## 3.4 Test

**Entry criteria:**
- Build exit met.

**Procedure:**
1. Run the regression selection per Playbook 15.
2. Execute the success-metric measurement path manually once end-to-end in a staging environment.
3. Verify failure modes from the design note actually behave as documented (inject the failure or simulate it).
4. Record results in the ticket: pass/fail per check, environment, build SHA.

**Exit criteria:**
- All regression checks green.
- Success-metric path verified in staging.
- Defects found are either fixed or logged as bugs with severity (Playbook 02).

## 3.5 Review

**Entry criteria:**
- Test exit met.

**Procedure:**
1. Open the feature PR (or the aggregate PR if work was split) with a description linking the ticket and design note.
2. Reviewer completes review per Playbook 04 within the SLA for the PR size.
3. Product Owner confirms the diff matches the accepted scope; scope creep is rejected or re-ticketed.

**Exit criteria:**
- PR approved by code reviewer and, where applicable, product owner.
- Zero unresolved blocking comments.
- All CI checks passing.

## 3.6 Release

**Entry criteria:**
- Review exit met.
- Release window open or on-demand release approved.

**Procedure:**
1. Follow Playbook 07 Release Management.
2. Enable the feature flag per the rollout plan (internal → 10% → 50% → 100% unless plan states otherwise).
3. Watch the golden signals for the affected services for 24 hours at each rollout step (Playbook 17).

**Exit criteria:**
- Feature at 100% or explicitly deferred with a new date.
- Success metric instrumented and reporting.
- Ticket moved to Done with a one-paragraph post-release note: what shipped, what was cut, what to watch.

---

# 4. Scope Change During Delivery

1. Any scope addition after Design exit requires a new intake entry. The original feature does not absorb it silently.
2. Scope cuts are allowed at any time if Product Owner records what was cut and why.
3. If cut scope changes the success metric, return to Design.

---

# 5. Definition of Done (Feature)

A feature is Done only when all of the following are true:

- [ ] Shipped to 100% of the target audience.
- [ ] Success metric instrumented and baseline captured.
- [ ] Design note and code docs updated.
- [ ] No severity-1 or severity-2 bugs open against it (Playbook 02).
- [ ] Feature flag removed or scheduled for removal within 30 days.
- [ ] Rollback path documented and tested once.

---

# 6. Escalation

| Condition | Escalate to | Maximum time |
|---|---|---|
| Design has blocker questions unresolved | Tech Lead + Product Owner joint call | 2 business days |
| Build blocked by cross-team dependency | Engineering Lead | 1 business day |
| Test reveals severity-1 defect | Incident path (Playbook 03) if production; otherwise Tech Lead same day | Immediate for prod |
| Release go/no-go disputed | Release Owner decides; Engineering Lead arbitrates | 4 hours |

---

# 7. Verification

- Ticket shows all six stage exit criteria checked with dates.
- Release record exists in the release log.
- Post-release note present on the ticket.

---
END OF DOCUMENT
