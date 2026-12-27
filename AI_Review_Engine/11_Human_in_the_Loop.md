# HUMAN IN THE LOOP

Version: 1.0
Status: Official
Phase: 8 — AI Review Engine
Authority: Mandatory

---

# 1. Purpose

This document defines where human judgment is mandatory, how escalation works, how AI confidence is used, and what override rights exist.

The engine accelerates human review. It does not replace it.

---

# 2. Mandatory Human Review Domains

AI findings in these domains may never be auto-closed. A named human must sign off.

| Domain | Examples | Required Signer |
|---|---|---|
| Architecture | Module boundaries, data ownership, service splits | Tech lead / architect |
| Security | All critical/high findings, auth changes, crypto | Security reviewer |
| Payments & billing | Pricing, proration, refunds, tax, ledger entries | Payments owner |
| Data migration | Schema changes, backfills, destructive operations | Data owner |
| Privacy & PII | New collection, retention, cross-border transfer | Privacy/compliance |
| Public API | Breaking changes, new external contract | API owner |
| Incident-adjacent | Changes touching an open incident's blast radius | Incident commander |

Rule: if the diff touches any file in the mandatory domains, the PR requires the corresponding human approval regardless of aggregate score.

---

# 3. Escalation Path

```
AI finding (needs_triage or high+)
   → Author triage (30 min during business hours)
   → Reviewer decision (1 business day)
   → Owner decision (3 business days)
   → Escalation: engineering manager + domain signer
   → Final: architecture/security board (weekly)
```

Escalation triggers:

1. SLA breach at any level (`09` §6).
2. Author and reviewer disagree on a high finding.
3. Two engineers dismiss the same rule inconsistently.
4. An incident root cause matches an open dismissed finding.

---

# 4. AI Confidence Thresholds

| Confidence | Behavior |
|---|---|
| ≥ 0.90 | Full finding with severity; still subject to gates |
| 0.70 – 0.89 | Full finding, flagged `medium` confidence in comment |
| < 0.70 | Emitted as `needs_triage` — no severity, not gated, must be human-labeled |
| < 0.50 | Suppressed entirely; logged for calibration only |

Promotions:

- A `needs_triage` item confirmed by a human becomes a full finding and increments the rule's true-positive count.
- A `needs_triage` item dismissed as FP increments the false-positive count.
- Rules producing >60% `needs_triage` output for 14 days are rewritten (see `08` §11).

Confidence is never used to auto-approve. High confidence speeds triage; it does not replace it.

---

# 5. Human Override Rights

Engineers and reviewers may override the engine. Overrides are recorded, not blocked.

| Override | Who | Evidence Required |
|---|---|---|
| Dismiss finding | Reviewer (owner for high+) | Reason code |
| Waive dimension | Owner team | Waiver entry with expiry (`07` §9) |
| Lower severity | Reviewer | Justification comment |
| Skip AI review for PR | Tech lead | Label `skip-ai-review` + reason in PR body |
| Disable rule | Engine owner | Calibration record |

Prohibited overrides:

- Blanket dismissal of all findings on a path.
- Permanent waivers without expiry.
- Disabling security rules repository-wide.

Every override is exported to the metrics pipeline and reviewed weekly.

---

# 6. When AI May Not Run

Do not run AI review when:

- The repository is classified restricted and no approved model provider exists.
- The PR contains credentials or secrets (detected by Stage 2) — strip first.
- The change is an emergency hotfix under an active incident with IC approval (post-incident review required within 48 hours).
- The author opts out under `09` anti-patterns rules — opt-out is logged and reported.

---

# 7. Human Review Checklist (Reviewer Side)

Before approving a PR with AI findings:

1. Read the aggregate score and the minimum dimension score.
2. Verify all critical findings are closed or genuinely non-existent.
3. Spot-check at least three AI findings for evidence quality.
4. Confirm mandatory-domain signers are present when applicable.
5. Confirm dismissed high findings have owner justification.
6. Confirm tests cover the changed behavior (not just the coverage number).

Approving without reading the diff remains a process violation, regardless of AI output.

---

# 8. Disagreement Protocol

When an engineer believes a finding is wrong:

1. Reply on the finding with evidence (link, counter-example, spec reference).
2. If unresolved within one business day, escalate per §3.
3. The escalation outcome is recorded as a rule fix or a standing exception.
4. Standing exceptions live in `.review/exceptions.yml` with owner and expiry.

Never resolve disagreements by silently ignoring the finding — it will re-fire on every subsequent PR.

---

# 9. Accountability

- The human approver is accountable for the merge decision, not the engine.
- AI output is advisory evidence in post-incident review; it never assigns blame.
- Repeated override abuse (see `12` metrics) triggers a process review, not an individual performance action.

---

END OF DOCUMENT