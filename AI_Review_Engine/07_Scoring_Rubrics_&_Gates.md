# SCORING RUBRICS & GATES

Version: 1.0
Status: Official
Phase: 8 — AI Review Engine
Authority: Mandatory

---

# 1. Purpose

This document defines the scoring rubric, the aggregate score, which conditions block a merge, and the baseline metrics the engine must track.

---

# 2. Rubric Structure

Every dimension (D1–D7) is scored 0–5. Scores are integers.

| Score | Meaning |
|---|---|
| 5 | Exemplary; no findings, or findings are informational only |
| 4 | Minor issues; all advisory findings accepted or dismissed with cause |
| 3 | Acceptable; some medium findings, none blocking |
| 2 | Below standard; blocking-class findings present but remediated in-PR |
| 1 | Failing; unremediated blocking findings |
| 0 | Not reviewed, or dimension not applicable and not waived |

A dimension scored 0 without a waiver fails the gate.

---

# 3. Dimension Weights

Weights reflect risk, not effort.

| Dimension | Weight |
|---|---|
| D3 Security | 0.25 |
| D1 Correctness | 0.25 |
| D4 Testing | 0.15 |
| D2 UI/Design | 0.10 |
| D6 Performance/Resilience | 0.10 |
| D5 Documentation | 0.08 |
| D7 Maintainability | 0.07 |
| **Total** | **1.00** |

---

# 4. Aggregate Score

```
Aggregate = Σ (weight_i × score_i)
```

Rounded to two decimals. Reported alongside the minimum dimension score, because a high aggregate must never mask a security score of 1.

---

# 5. Gate Table

| Gate ID | Condition | Effect |
|---|---|---|
| G-01 | Any `critical` finding open | Block merge |
| G-02 | Aggregate < 3.5 | Block merge |
| G-03 | D3 Security < 3 | Block merge |
| G-04 | D1 Correctness < 3 | Block merge |
| G-05 | More than 3 open `high` findings | Block merge |
| G-06 | Human approval missing (CODEOWNERS) | Block merge |
| G-07 | Stage 1 lint errors > 0 | Block merge |
| G-08 | Stage 2 static critical > 0 | Block merge |
| G-09 | AI review degraded (timeout/limit) | Warn only; post notice |
| G-10 | D5 Documentation < 2 | Block merge |
| G-11 | Stale suppression audit failures > 0 | Warn only |
| G-12 | Changed-line coverage < 80% (G-T1) | Block merge after promotion |

Blocking rules are machine-enforced by branch protection. Warn rules post a PR comment.

---

# 6. Severity → Disposition Matrix

| Severity | Default disposition | May be dismissed? | Requires reason? |
|---|---|---|---|
| critical | Block | No | — |
| high | Block until fixed or owner-overridden | Yes, owner only | Yes |
| medium | Comment | Yes | Yes |
| low | Comment | Yes | Optional |
| info | Log | Yes | No |

Owner override for `high` requires a second reviewer and a written justification recorded on the finding.

---

# 7. Baseline Metrics

The engine records these per repository, refreshed nightly:

| Metric | Definition | Initial Baseline |
|---|---|---|
| Findings per 100 LOC changed | total findings / changed LOC × 100 | Measure 2 weeks, then freeze |
| False-positive rate | dismissed(FP) / total closed | Target < 15% |
| Median time to first finding | push → first PR comment | Target < 3 min |
| Median triage time | open → acknowledged | Target < 1 business day |
| Gate pass rate | PRs passing all gates / total PRs | Target > 90% after stabilization |
| Reopen rate | reopened / fixed | Target < 5% |
| Aggregate score distribution | weekly histogram | Track drift ±0.2 |

Baseline changes require an explicit commit to `.review/baselines.yml` and review by the engine owner team.

---

# 8. Calibration Procedure

Quarterly:

1. Sample 50 findings stratified by severity and dimension.
2. Two humans independently label each as true positive or false positive.
3. Compute precision per rule class.
4. Rules below 80% precision → demote to advisory or delete.
5. Rules above 95% precision with volume → candidates for promotion to gating.
6. Record results in `.review/calibration/YYYY-QN.md`.

---

# 9. Waivers

A dimension may be waived only when:

- The dimension is genuinely not applicable (e.g., UI dimension on a CLI-only repo).
- A waiver file entry exists: `.review/waivers.yml`.
- Each waiver carries an owner and an expiry date (max 180 days).

```yaml
waivers:
  - dimension: D2
    scope: "cli/**"
    reason: "No user interface in scope"
    owner: "platform-team"
    expires: "2026-06-30"
```

Expired waivers fail the gate with `GATE.WAIVER_EXPIRED`.

---

# 10. Reporting

Every PR receives a summary block:

```
Review Engine · Aggregate 4.12 (min dim D4=3)
D1 4 · D2 5 · D3 4 · D4 3 · D5 4 · D6 4 · D7 5
Gates: PASS (0 critical, 1 high open, 4 medium)
```

Full detail is attached as a machine-readable artifact for the metrics pipeline.

---

END OF DOCUMENT