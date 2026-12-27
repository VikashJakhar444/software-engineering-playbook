# FINDINGS TRIAGE & WORKFLOW

Version: 1.0
Status: Official
Phase: 8 — AI Review Engine
Authority: Mandatory

---

# 1. Purpose

This document defines how findings are handled after they are emitted: false-positive handling, the acknowledge/dismiss/fix loop, ownership, SLAs, and deduplication.

A review engine that cannot triage its findings becomes noise and is abandoned.

---

# 2. The Loop

```
EMIT → TRIAGE (assign owner) → ACT (fix | dismiss | acknowledge) → VERIFY → CLOSE
```

Actors:

- **Author** — opened the PR; owns fixing findings in their diff.
- **Reviewer** — human approver; may dismiss with reason.
- **Owner** — team responsible for the affected component; required for high dismissals.
- **Engine** — emits, deduplicates, verifies, reports.

---

# 3. Actions and Requirements

| Action | Who | Requirement |
|---|---|---|
| `fix` | Author | Push commit; engine auto-verifies on next run |
| `ack` | Author/Reviewer | Records acknowledgment; does not close; starts SLA clock pause (max 1) |
| `dismiss` | Reviewer (owner for high+) | Reason code mandatory |
| `escalate` | Anyone | Moves to human security/architecture review |
| `merge` | Engine | Duplicate merged into canonical finding |

Dismissal reason codes:

- `FALSE_POSITIVE` — the finding is factually wrong.
- `WONT_FIX` — correct but accepted risk; requires owner sign-off for high+.
- `NOT_APPLICABLE` — dimension does not apply here.
- `OUT_OF_SCOPE` — issue exists but not introduced by this change; create a ticket instead.

`FALSE_POSITIVE` dismissals feed precision metrics (`12_Metrics_&_Feedback_Loop.md`). A rule with three FP dismissals in 30 days is flagged for calibration.

---

# 4. False-Positive Handling

Procedure when a finding is disputed:

1. Dismiss with `FALSE_POSITIVE` and a one-line justification.
2. Engine records the dismissal against `rule_id`.
3. If `rule_id` crosses the FP threshold, the rule is auto-demoted to advisory within one business day.
4. Quarterly calibration (`07` §8) reviews all FP-clustered rules.
5. Persistent FP sources are fixed in the prompt or rule, not by telling engineers to ignore them.

Engineers must not bypass findings with blanket ignores. Per-line ignores require a reason (see `02` §8).

---

# 5. Ownership

- Every finding is assigned an owner team via CODEOWNERS mapping on the touched path.
- If no owner maps, the default owner is the repository maintainers team.
- Owner teams receive a weekly digest of open findings in their scope.
- Unowned findings older than 30 days are escalated to the engineering manager of the default owner.

---

# 6. SLA by Severity

| Severity | Acknowledge | Resolve or Waive | Enforcement |
|---|---|---|---|
| critical | 4 hours | Same day (24 h) | Auto-escalate to on-call at breach |
| high | 1 business day | 3 business days | Block merge; escalate to owner at breach |
| medium | 3 business days | 10 business days | Comment; weekly digest |
| low / info | Best effort | Next sprint | Monthly digest |

SLA clocks pause only for `ack` with an active plan, and pause once per finding. SLA breaches post to the team channel and appear on the weekly metrics report.

---

# 7. Deduplication

Dedup happens before findings reach the PR comment.

Key: `(rule_id, normalized_path, symbol_or_line_hash)`.

Rules:

1. Exact key match → keep highest severity, merge evidence arrays.
2. Same rule, same symbol, different line → merge into one finding listing all lines.
3. Overlapping findings from different roles (e.g., SECURITY and CODE both flag the same catch block) → keep the higher-severity role's finding; attach the other as `related`.
4. Findings matching an existing open finding on the same branch → suppressed as `ALREADY_REPORTED`.
5. Maximum 10 posted comments per PR. Overflow becomes a single summary comment with the full report attached as an artifact.

---

# 8. Verification of Fixes

1. Engine re-runs on the new push, scoped to previously affected paths first (fast path).
2. A fixed finding whose rule no longer fires → `CLOSED_VERIFIED`.
3. A fixed finding that still fires → `REOPENED`, severity bumped one level for 14 days.
4. Three reopens on the same finding → forced escalation to owner with `PERSISTENT_ISSUE` label.

---

# 9. Weekly Triage Ritual

For each team, 30 minutes per week:

1. Review open critical/high findings (must be zero or explained).
2. Review FP dismissals from the prior week; propose rule fixes.
3. Review SLA breaches.
4. Update ownership for unassigned findings.
5. Record decisions in `.review/triage/YYYY-WW.md`.

---

# 10. Anti-Patterns (Prohibited)

- Dismissing all findings on a file to clear a gate.
- Reassigning findings to a different team to stop the SLA clock.
- Editing prompts mid-week to silence a specific finding without calibration.
- Closing findings without a verification run.

---

END OF DOCUMENT