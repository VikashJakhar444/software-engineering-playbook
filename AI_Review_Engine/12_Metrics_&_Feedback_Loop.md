# METRICS & FEEDBACK LOOP

Version: 1.0
Status: Official
Phase: 8 — AI Review Engine
Authority: Mandatory

---

# 1. Purpose

This document defines the metrics that determine whether the engine is working, how they are computed, the tuning cadence, and how corrections flow back into prompts and rules.

---

# 2. Core Quality Metrics

| Metric | Definition | Target |
|---|---|---|
| Precision | TP / (TP + FP) per rule class | ≥ 0.90 to gate; ≥ 0.75 to stay active |
| Recall | TP / (TP + FN), from sampled human review | ≥ 0.60 for code dimension |
| F1 | Harmonic mean of precision and recall | Track trend, no hard target |
| Accepted-suggestion rate | suggestions applied as-is / suggestions offered | ≥ 0.40 |
| Time saved | (baseline review minutes − actual review minutes) × PRs | Positive and growing |
| Noise rate | findings dismissed as FP or WONT_FIX / total closed | ≤ 0.15 |
| Reopen rate | reopened / fixed | ≤ 0.05 |

True positive (TP): finding judged valid by a human at triage or verified as fixed.
False positive (FP): dismissed with `FALSE_POSITIVE`.
False negative (FN): issues found by humans or incidents that the engine missed, captured through sampling.

---

# 3. Efficiency Metrics

| Metric | Definition | Target |
|---|---|---|
| Median time to first finding | push → first comment | ≤ 3 min |
| Median triage time | open → acknowledged | ≤ 1 business day |
| Review cycle time | PR open → merge | Improve vs pre-engine baseline |
| AI stage cost per PR | tokens + compute | Declining per quarter |
| Comment volume | comments per PR | ≤ 10 (hard), median ≤ 3 |

Time saved measurement: compare the median review cycle time of the 90 days before engine adoption against the current 90 days, controlling for PR size bands (S/M/L/XL).

---

# 4. Coverage Metrics

| Metric | Definition |
|---|---|
| Dimension coverage | % of PRs where all applicable dimensions ran |
| Degradation rate | % of runs with `AI_REVIEW_DEGRADED` |
| Rule firing breadth | # repositories / paths where each rule fires |
| Dormant rules | rules with zero findings in 90 days → candidates for removal |

---

# 5. Data Collection

1. Every finding and disposition is written to the findings store (append-only).
2. PR metadata (size band, cycle time, approvals) joins on PR number.
3. Nightly job computes daily aggregates; weekly job computes precision/recall from labeled samples.
4. Dashboards: per-repository health, per-rule precision, trend of aggregate score.
5. Retention: 13 months, to support year-over-year comparison.

---

# 6. Sampling for Recall

Precision is measurable from dispositions. Recall requires sampling:

1. Weekly, sample 20 merged PRs stratified by size band.
2. A human reviewer lists issues the engine did not report.
3. Each missed issue is classified: `SHOULD_HAVE_CAUGHT`, `OUT_OF_SCOPE`, `ACCEPTABLE_GAP`.
4. `SHOULD_HAVE_CAUGHT` items become prompt additions or new rules (see §7).
5. Recall is computed monthly from these samples.

Without this loop, the engine optimizes only for low noise and silently loses coverage.

---

# 7. Feeding Corrections Back

Correction sources → destinations:

| Source | Destination |
|---|---|
| FP dismissals (clustered by rule) | Rule tuning or deletion in `.review/rules/` |
| Missed issues from recall sampling | New checklist item in the role prompt |
| Reopened findings | Prompt emphasis on that failure mode |
| Accepted suggestion patterns | Codify as deterministic rule if machine-checkable |
| Incident postmortems | Permanent rules (`13_Regression_Prevention.md`) |
| Calibration results | Severity mappings, gate promotion/demotion |

Never edit prompts ad hoc. Every prompt change ships with a version bump and a before/after evaluation on a fixed 50-finding benchmark set.

---

# 8. Tuning Cadence

| Cadence | Activity |
|---|---|
| Weekly | Triage review; FP cluster check; SLA breaches |
| Biweekly | Prompt version evaluation on benchmark set |
| Monthly | Rule firing breadth; dormant rule cleanup |
| Quarterly | Full calibration (`07` §8); gate promotion/demotion |
| Per incident | Rule addition within 5 business days of postmortem |

---

# 9. Health Alerts

Alert the engine owner team when:

- Precision of any gating rule < 0.80 over 7 days → auto-demote to advisory.
- Noise rate > 0.25 for 7 days → pause AI stage, investigate.
- Degradation rate > 0.10 for 3 days → infrastructure review.
- Accepted-suggestion rate < 0.15 → prompt quality review.
- Zero findings for a dimension that historically fires → pipeline break suspected.

---

# 10. Reporting

Weekly report published to the engineering channel:

```
Review Engine Weekly — week 12
Precision (gating rules): 0.93 · Noise rate: 0.09 · Reopen: 0.03
Findings: 412 (critical 6, high 48) · Dismissed FP: 37
Accepted suggestions: 54% · Median triage: 0.8d
Rule changes: 2 tuned, 1 added (from incident INC-2210), 1 retired
Gate pass rate: 94%
```

---

END OF DOCUMENT