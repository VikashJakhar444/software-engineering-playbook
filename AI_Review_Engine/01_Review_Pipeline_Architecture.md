# REVIEW PIPELINE ARCHITECTURE

Version: 1.0
Status: Official
Phase: 8 — AI Review Engine
Authority: Mandatory

---

# 1. Purpose

This document defines the ordered stages of the review pipeline, where each stage runs, and how findings flow to a merge decision.

---

# 2. Stage Model

Five stages, strictly ordered. A later stage never runs if an earlier stage fails hard.

```
Stage 1  Lint and Format        deterministic   ~seconds
Stage 2  Static Analysis        deterministic   ~seconds
Stage 3  AI Review              model           ~30-120s
Stage 4  Human Review           human           hours-days
Stage 5  Merge Gate             policy          instant
```

| Stage | Tool Class | Failure Mode | Blocks Merge? |
|---|---|---|---|
| 1 Lint | ESLint, Ruff, Clippy | Errors fail, warnings pass | Yes (errors) |
| 2 Static | Type check, SAST, SCA | Critical/High fail | Yes (Critical) |
| 3 AI Review | LLM reviewer | Findings classified by severity | Per gate config |
| 4 Human Review | CODEOWNERS | Approval required | Yes |
| 5 Merge Gate | Branch protection | Any unmet rule | Yes |

---

# 3. Gating vs Advisory

Every finding class is assigned exactly one mode.

**Gating** — the check can block a merge.

- Deterministic lint errors.
- Critical security findings.
- Missing tests on changed lines above threshold.
- Rubric aggregate score below the gate floor.

**Advisory** — the check comments but never blocks.

- Naming and style suggestions.
- Documentation gaps.
- Performance hints without measurement.
- Any AI finding whose precision has not been proven.

Promotion rule: an advisory class becomes gating only after 30 consecutive days at ≥90% precision with fewer than 5 false-positive dismissals per 100 findings.

---

# 4. Where It Runs

| Trigger | Scope | Latency Budget | Purpose |
|---|---|---|---|
| Pre-commit | Staged diff | < 10 s | Stage 1 only |
| Pre-push | Branch diff vs main | < 60 s | Stages 1-2 |
| CI on PR | PR diff | < 5 min total | Stages 1-3 |
| Nightly | Full repository | Unbounded | Deep AI review, docs, coverage |
| Post-merge | Merged diff | Best effort | Feedback capture, baseline update |

Pre-commit runs Stage 1 only. Running model inference on every keystroke cycle is unacceptable.

---

# 5. State Flow

A finding moves through a finite state machine.

```
OPEN ──acknowledge──> ACKNOWLEDGED ──fix──> FIXED
  │                        │
  │                        └──dismiss──> DISMISSED (with reason)
  └──duplicate──> MERGED (into canonical finding)
  
FIXED ──verified──> CLOSED
FIXED ──reopened──> OPEN
```

Rules:

1. Every state transition records actor, timestamp, and reason.
2. `DISMISSED` requires a reason code: `FALSE_POSITIVE`, `WONT_FIX`, `NOT_APPLICABLE`, `OUT_OF_SCOPE`.
3. A `FIXED` finding that reappears in a later run becomes `REOPENED` and bumps its severity one level for 14 days.
4. `MERGED` findings keep a pointer to the canonical finding for metrics.

---

# 6. Diff Computation

The engine reviews the effective change set:

1. Compute `merge-base(target_branch, head_branch)`.
2. Collect changed files from `git diff --name-only`.
3. Map changed lines per file from the unified diff.
4. Expand context by N=3 lines for correctness checks.
5. Exclude files matching ignore rules.
6. Cap at `MAX_FILES=200` and `MAX_LINES=20000`. Beyond the cap, switch to whole-file review for the 50 largest diffs and emit an advisory that deep review is deferred to nightly.

---

# 7. Ordering and Parallelism

Within a PR run:

- Stages 1 and 2 run in parallel.
- Stage 3 starts only after stages 1-2 complete without hard failure.
- Dimension sub-reviews inside stage 3 run in parallel (code, security, tests, docs) but write to a single findings store with a deterministic sort: severity desc, file asc, line asc.
- The merge gate reads only the final consolidated report.

---

# 8. Idempotency and Re-Runs

- Findings are keyed by `(rule_id, path, line_hash, content_hash)`.
- Re-running the engine on an unchanged diff must produce identical finding keys.
- Changed line numbers due to upstream edits invalidate old findings automatically via `line_hash`.
- Superseded findings from the previous run are auto-closed with reason `SUPERSEDED`.

---

# 9. Failure Handling

| Failure | Behavior |
|---|---|
| Lint tool crash | Stage fails, merge blocked, error surfaced in PR |
| Model timeout | Stage 3 degrades to advisory with notice `AI_REVIEW_DEGRADED` |
| Model rate limited | Retry 3 times with exponential backoff, then degrade |
| Reporter unavailable | Findings cached locally, retry job runs |
| Partial dimension failure | Other dimensions proceed; failed dimension marked `UNAVAILABLE` |

Never fail open on Stage 2 (static security). Fail open on Stage 3 is permitted only with a visible PR notice.

---

# 10. Configuration Surface

All pipeline behavior is declared in one file at repository root: `.review/engine.yml`.

```yaml
version: 1
stages:
  lint: { enabled: true, gating: true }
  static: { enabled: true, gating: true, fail_on: [critical] }
  ai_review:
    enabled: true
    gating: false          # advisory until precision proven
    dimensions: [code, security, tests, docs]
    timeout_seconds: 180
human_review:
  required_approvals: 1
  codeowners_required: true
gates:
  min_rubric_score: 3.5
  max_blocking_findings: 0
```

Configuration changes require review from the Review Engine owner team (see `13_Regression_Prevention.md` for ownership).

---

END OF DOCUMENT
