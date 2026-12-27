# BUG TRIAGE & FIX PLAYBOOK

Version: 1.0
Status: Official
Phase: 4 — Engineering Playbooks
Authority: Mandatory

---

# 1. Trigger

A defect is reported by a user, support, monitoring, or a developer. This playbook runs from report to verified fix with regression protection. Feature defects found during delivery (Playbook 01, Test stage) follow this playbook for triage and fix as well.

---

# 2. Severity and Priority

Severity measures impact. Priority measures scheduling. They are assigned independently.

## 2.1 Severity Matrix

| Severity | Definition | Examples |
|---|---|---|
| S1 — Critical | Data loss, security breach, complete outage of a core path, legal/compliance exposure | Payment ledger corruption, auth bypass, primary API 5xx for all users |
| S2 — Major | Core path broken for a significant subset, no workaround or workaround is painful | Checkout fails for one payment provider, search returns wrong results for a query class |
| S3 — Minor | Non-core path broken or wrong, workaround exists and is reasonable | Filter state lost on refresh, typo in error message shown to users, wrong currency symbol in a rarely used report |
| S4 — Cosmetic | No functional impact | Padding misalignment, log wording, unused label |

## 2.2 Priority Matrix

| Priority | Meaning | Scheduling rule |
|---|---|---|
| P0 | Fix now, interrupt other work | Only for S1 |
| P1 | Fix in current sprint | S2 by default; S1 already P0 |
| P2 | Fix in next sprint | S3 by default |
| P3 | Backlog with a target quarter | S4; may be closed as won't-fix with justification |

**Default mapping:** S1→P0, S2→P1, S3→P2, S4→P3. Deviations require a comment explaining why.

---

# 3. Reproduction Requirements

A bug without reproduction steps is a lead, not a bug. The reporter must supply:

1. Environment (prod/staging/local, region, build SHA or version).
2. Exact steps from a clean state, numbered.
3. Expected result and actual result.
4. Frequency (always / intermittent N of M attempts / once).
5. Evidence: screenshot, video, log excerpt with timestamp, or trace ID.

**Triage may proceed without full reproduction only for S1** (fix what you can see; log a follow-up for root cause) or when monitoring provides an automated reproduction (failing test, error signature).

**Intermittent bugs:** require at least three observed occurrences with timestamps before being treated as reproducible. Attach all three to the ticket.

---

# 4. SLA by Severity

| Severity | Acknowledge | Fix or mitigated in prod | Root cause documented |
|---|---|---|---|
| S1 | 15 minutes (business hours) / 30 minutes (on-call) | 4 hours | 3 business days |
| S2 | 4 business hours | 5 business days | 10 business days |
| S3 | 1 business day | 20 business days | Not required; note in ticket |
| S4 | 3 business days | Best effort, scheduled | Not required |

Mitigation counts as fix for SLA purposes only if the user-visible impact is gone (feature flag off, rollback, temporary guard). The permanent fix clock does not reset.

---

# 5. Triage Procedure

1. **Intake.** New bug lands in the `bugs/inbox` queue with reporter fields from Section 3.
2. **Classify.** An on-duty engineer (rotation, weekly) assigns severity and priority within the acknowledge SLA. Classification requires reproducing or validating evidence.
3. **Dedupe.** Search open bugs for the same signature (error message, stack frame, affected endpoint). If found, merge and link; do not duplicate.
4. **Route.** Assign owner by subsystem ownership map. Unassignable bugs go to the Engineering Lead within 1 business day.
5. **Confirm.** Owner accepts or disputes severity within the acknowledge SLA. Disputes resolve with the Engineering Lead within 4 hours.
6. **Schedule.** P0/P1 enter the current sprint immediately. P2/P3 enter the backlog with a target.

---

# 6. Fix Workflow

1. **Reproduce locally or in staging.** If not reproducible, mark `needs-info` and return to reporter; SLA pauses but total age is tracked.
2. **Root cause first.** Comment states the root cause before code is written. "Fixed by changing X" without a cause statement is rejected at review.
3. **Fix on a branch from main.** Reference the bug ID in the branch name (`fix/BUG-1234-short-description`).
4. **Write a regression test that fails before the fix and passes after.** Attach the failing run output (red) to the ticket.
5. **Fix with minimal diff.** Do not refactor adjacent code in the same PR (see Playbook 05).
6. **Self-review against the checklist:**
   - [ ] Regression test exists and was observed failing pre-fix.
   - [ ] No new warnings, lint errors, or type errors.
   - [ ] Affected contract/API documented if behavior changed.
   - [ ] Rollback path known (revert is clean).
7. **Request review** per Playbook 04. S1/S2 fixes require review within 2 hours; S3/S4 follow normal SLA.
8. **Merge and deploy** per Playbook 07. S1/S2 use the expedited path in Playbook 16 if the release train is closed.
9. **Verify in production.** Owner confirms the error signature is gone (log query, metric, or manual check) and records the query/result on the ticket.
10. **Close.** Ticket closes only when production verification is attached. Reporter is notified.

---

# 7. Regression Protection

Every fix adds one or more of the following, chosen by impact:

| Fix type | Required protection |
|---|---|
| Logic bug | Unit test reproducing the bug |
| API/contract bug | Contract test + consumer-visible behavior test |
| Data bug | Fixture-based test with the corrupted/edge data shape |
| UI bug | Component test; visual regression test if the area has a baseline |
| Race/concurrency bug | Deterministic test with controlled interleaving or a stress test with a stated pass criterion |
| Infra/config bug | Scripted config validation test in CI |

**Rule:** A fix without a regression test is incomplete. If a deterministic test is genuinely impossible, the ticket must state why and link to a monitoring alert that would catch recurrence.

---

# 8. Won't-Fix and Duplicate Closure

- **Won't-fix:** Requires a comment with the reason (works as intended / not worth cost / obsolete). Product Owner sign-off for any S3 or above.
- **Duplicate:** Link to the canonical ticket; original keeps history.
- **Cannot reproduce:** After two reporter chases with no response over 10 business days, close with `stale`. Monitor the error signature for 30 days; if it recurs with evidence, reopen automatically.

---

# 9. Escalation

| Condition | Escalate to | Time |
|---|---|---|
| S1 not mitigated within 2 hours | Incident path (Playbook 03) | Immediate |
| Severity dispute unresolved | Engineering Lead | 4 hours |
| Bug age exceeds 2× its SLA | Engineering Lead in weekly triage review | Weekly |
| Same signature appears 5+ times in a month | Technical Debt register (Playbook 10) | Next register review |

---

# 10. Verification

- Production verification query/result attached before close.
- Regression test linked in the PR and present in the suite.
- SLA metrics recorded (time to acknowledge, time to fix) for the monthly quality report.

---
END OF DOCUMENT
