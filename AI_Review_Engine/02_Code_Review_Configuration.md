# CODE REVIEW CONFIGURATION

Version: 1.0
Status: Official
Phase: 8 — AI Review Engine
Authority: Mandatory

---

# 1. Purpose

This document specifies what the AI code reviewer checks by default, how findings are scoped, and the exact output format.

---

# 2. Default Check Classes

Ten classes fire on every diff unless explicitly disabled.

| ID | Class | Severity Default | Description |
|---|---|---|---|
| C01 | Correctness smell | High | Logic that is likely wrong on edge inputs |
| C02 | Error handling | High | Swallowed errors, unhandled rejections, bare catches |
| C03 | Null/undefined safety | Medium | Unguarded dereference, optional chaining misuse |
| C04 | Naming | Low | Misleading, inconsistent, or non-idiomatic names |
| C05 | Duplication | Medium | Repeated logic that should be extracted once (rule of three) |
| C06 | Complexity | Medium | Function > 50 lines or cyclomatic complexity > 10 |
| C07 | Resource leaks | High | Unclosed streams, connections, timers, subscriptions |
| C08 | Concurrency | High | Race conditions, unsynchronized shared state |
| C09 | API misuse | Medium | Wrong arguments, ignored return values, contract violations |
| C10 | Dead code | Low | Unreachable or unreferenced definitions introduced by the diff |

---

# 3. Correctness Smells — Detailed Triggers

The reviewer flags these specific patterns:

1. Boundary conditions: off-by-one, empty collection, single-element, max-size inputs.
2. Comparison of floats with `==`.
3. Mutable default arguments (Python), captured loop variables (JS/Go closures).
4. Early returns that skip cleanup.
5. `finally` blocks that swallow or mask exceptions.
6. Integer division where floating point is intended.
7. Time and timezone assumptions (`new Date()`, naive datetimes).
8. Stringly-typed comparisons where enums exist.
9. Ignored promise rejections / unawaited async calls.
10. State mutation of function parameters.

Each flag must include: the triggering line, a concrete failing input when one can be constructed, and the proposed fix.

---

# 4. Error Handling Rules

- A `catch` block that logs and continues without recovery is `High` unless the call site documents tolerance.
- A function returning `null`/`undefined` on failure where callers expect a value is `High`.
- Errors must not be converted to falsy success values (`return err ? null : data`).
- Rethrown errors must preserve the cause (`new Error("...", { cause: e })`).
- Retryable failures must be classified; generic retry loops over all exceptions are `Medium`.

---

# 5. Naming Rules

| Violation | Example | Severity |
|---|---|---|
| Boolean not named as predicate | `status` holding true/false | Low |
| Abbreviation abuse | `usrMgrCrt` | Low |
| Hungarian notation | `strName` | Low |
| Inconsistent casing across siblings | `getUser` vs `fetch_user` | Low |
| Misleading name | `list` that returns a single item | Medium |

Naming findings are advisory and never gate.

---

# 6. Duplication Rules

- Extract only at three or more occurrences (rule of three).
- Similar-but-divergent code is flagged as `MEDIUM` with a note: "converge or document divergence."
- Never suggest merging code that differs only superficially across domain boundaries.
- Cross-file duplication is reported only when both files are in the diff or the shared module exists.

---

# 7. File and Line Scoping

Scope resolution order:

1. **Diff lines:** findings anchored to added/modified lines.
2. **Context window:** ±3 lines for interaction checks.
3. **Call graph:** one hop into unchanged callers when the diff changes a public signature.
4. **Whole file:** only for files under 500 lines when a signature change is detected.

Scoping limits:

- Maximum 50 findings per run. Surplus findings are aggregated with a summary line.
- Maximum 3 findings per file per run. Additional findings are summarized as "N more in this file."
- Never report issues in generated code (`*.generated.*`, `*_pb2.py`, `dist/`, `build/`).

---

# 8. Ignore Rules

Ignored paths (defaults):

```
node_modules/
vendor/
dist/
build/
*.min.js
*.generated.*
migrations/*.sql
__snapshots__/
coverage/
```

Per-line suppression:

```python
user = load_config()  # review:ignore C04 -- domain term "user" is intentional
```

Suppression rules:

1. Every ignore requires a reason after `--`.
2. Suppressions older than 180 days are reported as findings (stale suppression audit).
3. Global ignores require owner-team approval in `.review/engine.yml`.
4. Security classes (C01, C02, C07, C08) cannot be suppressed per-line; only file-level with owner approval.

---

# 9. Output Format

Every finding is emitted as a structured record.

```json
{
  "rule_id": "C02.SWALLOWED_CATCH",
  "dimension": "code",
  "severity": "high",
  "path": "src/billing/invoice.ts",
  "line": 142,
  "end_line": 145,
  "message": "Catch block logs and continues; invoice state may be partially written.",
  "suggestion": "Rethrow after logging, or return a typed failure so the caller can retry.",
  "confidence": 0.86,
  "evidence": ["line 143: console.error(e)", "line 144: return;"],
  "fixable": true
}
```

Severity vocabulary is closed: `critical | high | medium | low | info`. No other values are valid.

---

# 10. Human-Readable Rendering

PR comments render the JSON above as:

```
[AI] HIGH C02.SWALLOWED_CATCH — src/billing/invoice.ts:142
Catch block logs and continues; invoice state may be partially written.
Suggestion: Rethrow after logging, or return a typed failure so the caller can retry.
Confidence: 0.86 · Rule C02 · Reply `ack`, `dismiss <reason>`, or `fix`.
```

The `[AI]` prefix is mandatory (see `14_Ethics_&_Bias_Checks.md`).

---

# 11. Configuration Example

```yaml
code_review:
  checks:
    C01: { enabled: true, severity: high }
    C04: { enabled: true, severity: low, gating: false }
    C05: { enabled: true, threshold_occurrences: 3 }
    C06: { enabled: true, max_lines: 50, max_complexity: 10 }
  scope:
    context_lines: 3
    max_findings: 50
    max_per_file: 3
  output:
    format: json
    render: github_comment
```

---

END OF DOCUMENT
