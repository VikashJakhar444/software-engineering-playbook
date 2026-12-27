# REGRESSION PREVENTION

Version: 1.0
Status: Official
Phase: 8 — AI Review Engine
Authority: Mandatory

---

# 1. Purpose

This document defines how past incidents and bugs become permanent review rules, how the "never again" checklist grows, and who owns each rule.

---

# 2. Principle

Every production incident whose root cause was code-reviewable must leave behind at least one durable check. A postmortem that ends with "we will be more careful" is incomplete.

---

# 3. Incident → Rule Procedure

1. **Postmortem filed** with a root cause classified as `REVIEWABLE` or `NOT_REVIEWABLE`.
2. **Within 5 business days** of a `REVIEWABLE` root cause, the incident owner opens a rule request:
   - `rule_id` proposal
   - triggering code pattern (the actual offending snippet, anonymized)
   - detection approach: deterministic lint, AI checklist item, or test
   - severity and gating intent
3. **Engine owner team** reviews the request. Outcomes: `ACCEPTED`, `MERGED_INTO_EXISTING`, `REJECTED_WITH_REASON`.
4. **Accepted rules** ship in the next prompt/rule version with benchmark evaluation (`12` §7).
5. **Verification**: the rule must fire on the original offending commit in a replay test.

Replay tests are mandatory. A rule that cannot detect the incident it was created for is not a rule.

---

# 4. Never-Again Checklist

The checklist lives at `.review/never_again.md` and grows monotonically. Current mandatory entries (representative):

- Never catch and continue without recovery on payment paths.
- Never trust client-supplied tenant or role fields.
- Never build SQL by string concatenation.
- Never disable TLS verification in any environment, including tests that hit real hosts.
- Never add a retry loop without backoff, jitter, and a retry cap.
- Never release a lock in a `finally` that the function does not own.
- Never parse user-supplied URLs without an allowlist when the destination is internal.
- Never ship a schema migration without a tested rollback.
- Never log secrets, tokens, or full PII payloads.
- Never merge a feature-flag change that defaults a security control to off.
- Never add an N+1 query pattern on a page that renders >20 rows.
- Never update a snapshot test without reading the diff.

Each entry maps to at least one rule ID. Entries are added only, never silently removed; removal requires a calibration record showing the underlying risk no longer exists.

---

# 5. Rule Ownership

| Rule Class | Owner |
|---|---|
| Security rules | Security engineering |
| Payment/billing rules | Payments owner team |
| Data/migration rules | Data platform team |
| Performance rules | Platform/SRE |
| General code rules | Engine owner team |
| UI/design rules | Design systems team |
| Documentation rules | Engine owner team + tech writers |

Ownership obligations:

1. Respond to rule-related FP reports within 5 business days.
2. Review their rules at quarterly calibration.
3. Retire or rewrite rules that fall below 80% precision.

Unowned rules are disabled after 90 days of unresponsiveness.

---

# 6. Rule Registry

Every rule has a registry entry in `.review/rules/registry.yml`:

```yaml
- id: C02.PAYMENT_SWALLOWED_ERROR
  class: code
  severity: critical
  gating: true
  owner: payments-team
  source_incident: INC-2210
  added: 2026-03-14
  precision_30d: 0.97
  prompt_version: CODE_REVIEWER v9
  replay_test: tests/replay/inc_2210.*
```

Registry fields are mandatory. Rules without a complete entry fail CI on the engine repository.

---

# 7. Regression Types Handled

| Regression | Prevention Mechanism |
|---|---|
| Code bug recurred | Deterministic rule or prompt checklist item |
| Review missed it | Recall sampling (`12` §6) → prompt update |
| Rule was removed prematurely | Removal requires calibration record |
| Fix reverted by later PR | `REOPENED` path + severity bump (`01` §5) |
| Fix applied only in one service | Cross-repository rule distribution |
| Incident in an unmonitored path | Path coverage audit quarterly |

---

# 8. Cross-Repository Distribution

Central rule pack:

1. Rules are authored in the engine repository, versioned, and published as a package.
2. Repositories pin a rule pack version; monthly upgrade PR is automated.
3. Incident-derived rules ship as a `hot` channel with 7-day mandatory adoption.
4. Repositories may add local rules, but local rules cannot be gating without engine-owner approval.

---

# 9. Effectiveness Review

Quarterly, for each incident-derived rule:

- Did it fire at least once? If not → is the risk still present? If yes, improve detection; if no, retire with record.
- Precision ≥ 0.80? If not → tune.
- Did a similar incident recur despite the rule? → the rule is insufficient; escalate to a deterministic check or a test.

---

END OF DOCUMENT