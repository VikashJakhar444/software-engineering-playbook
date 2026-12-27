# CI INTEGRATION

Version: 1.0
Status: Official
Phase: 8 — AI Review Engine
Authority: Mandatory

---

# 1. Purpose

This document defines how the review engine wires into CI: job topology, status checks, PR comment format, diff-scoped execution, and performance budgets.

---

# 2. Job Topology

Three jobs per pull request:

| Job | Stages | Timeout | Runs On |
|---|---|---|---|
| `review-fast` | 1 Lint + 2 Static | 3 min | Every PR, required check |
| `review-ai` | 3 AI Review | 5 min | Every PR, required check after promotion |
| `review-nightly` | Full-repo deep review | 60 min | Scheduled, non-blocking |

`review-ai` may be non-blocking (advisory) during the precision-proving period. Its status check exists either way so the promotion path is a configuration flip, not a pipeline rewrite.

---

# 3. Example Workflow Concepts (GitHub Actions)

Conceptual wiring — adapt names to your platform:

```yaml
name: review-engine
on:
  pull_request:
    paths-ignore: ["**.md", "docs/**"]
jobs:
  review-fast:
    runs-on: ubuntu-latest
    timeout-minutes: 3
    steps:
      - uses: actions/checkout@v4
        with: { fetch-depth: 0 }
      - name: Lint
        run: review-engine lint --diff origin/${{ github.base_ref }}
      - name: Static
        run: review-engine static --diff origin/${{ github.base_ref }} --format sarif
      - uses: github/codeql-action/upload-sarif@v3
        if: always()
        with: { sarif_file: results/static.sarif }

  review-ai:
    needs: review-fast
    runs-on: ubuntu-latest
    timeout-minutes: 5
    steps:
      - uses: actions/checkout@v4
        with: { fetch-depth: 0 }
      - name: AI review (diff-scoped)
        run: review-engine ai --diff origin/${{ github.base_ref }} --out findings.json
      - name: Post PR comment
        if: always()
        run: review-engine comment --findings findings.json --mode ${{ vars.AI_GATE_MODE }}
      - name: Upload artifact
        if: always()
        uses: actions/upload-artifact@v4
        with: { name: findings, path: findings.json }
```

---

# 4. Status Checks

Required checks configured in branch protection:

| Check name | Source | Blocking? |
|---|---|---|
| `review-fast / lint` | Stage 1 | Yes |
| `review-fast / static` | Stage 2 | Yes |
| `review-ai / gate` | Stage 3 + gate evaluation | Yes after promotion |
| `review-ai / comment` | Stage 3 reporting | No |
| `ci / tests` | Test suite | Yes |
| `ci / build` | Build | Yes |

Gate evaluation is a separate job step so a comment failure never blocks, but a gate failure always does.

---

# 5. PR Comment Format

One consolidated comment per run, edited in place (never spammed).

```markdown
## Review Engine Report — run #14 (AI-assisted)

**Aggregate 4.12** · min dimension D4=3 · Gates: PASS

| Sev | Count | Open |
|---|---|---|
| critical | 0 | 0 |
| high | 1 | 1 |
| medium | 4 | 2 |
| low | 3 | 3 |

### Open findings

**[AI] HIGH C02.SWALLOWED_CATCH — src/billing/invoice.ts:142**
Catch block logs and continues; invoice state may be partially written.
Suggestion: rethrow after logging, or return a typed failure.
Confidence 0.86 · `ack` · `dismiss <reason>` · `fix`

<details><summary>6 lower-severity findings</summary>…</details>

<sub>Findings: JSON artifact · Rules: v12 · Prompt: CODE_REVIEWER v8</sub>
```

Rules:

1. Exactly one top-level comment per run; update via comment ID.
2. Maximum 10 inline review threads; the rest go in the summary.
3. Every comment carries the `[AI]` label.
4. Stale findings from superseded runs are edited out or marked superseded.

---

# 6. Diff-Scoped Runs

The engine always receives an explicit diff range:

```
review-engine <stage> --diff <base_sha>..<head_sha>
```

Fallbacks:

- Shallow clone without base → fetch base explicitly; fail if unavailable.
- Force-push → recompute merge base; discard findings from the old head.
- Re-run requested → same diff range produces identical finding keys (see `01` §8).

Path filters: skip runs when all changed files are documentation-only, unless `paths-ignore` is overridden by a security label on the PR.

---

# 7. Performance and Timeouts

| Budget | Value | Action on Breach |
|---|---|---|
| Stage 1 wall time | ≤ 60 s | Fail job |
| Stage 2 wall time | ≤ 120 s | Fail job |
| Stage 3 wall time | ≤ 240 s | Degrade to advisory + notice |
| Stage 3 tokens per run | ≤ 300k input | Truncate context, prioritize changed files |
| Findings per run | ≤ 50 | Aggregate surplus |
| Comments per PR | ≤ 10 | Consolidate |

Cost control: cancel superseded runs when a new push arrives (`concurrency` group keyed on PR number with `cancel-in-progress: true`).

---

# 8. Secrets and Data Handling

- Repository secrets are never included in prompts.
- Source code sent to a model provider requires an approved provider configuration and a data-handling agreement.
- PII detected in the diff is masked before prompt assembly (see `14_Ethics_&_Bias_Checks.md`).
- Findings artifacts are retained 90 days; raw prompts are not persisted.

---

# 9. Rollout Sequence

1. Week 1–2: `review-fast` required; `review-ai` runs and comments, not required.
2. Week 3–6: collect precision metrics; tune prompts and rules.
3. Week 7: promote `review-ai / gate` to required for repositories above precision threshold.
4. Week 8+: enable gates per `07` table; monitor gate pass rate for regressions.

---

END OF DOCUMENT