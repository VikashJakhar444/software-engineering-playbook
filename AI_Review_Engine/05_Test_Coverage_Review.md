# TEST COVERAGE REVIEW

Version: 1.0
Status: Official
Phase: 8 — AI Review Engine
Authority: Mandatory

---

# 1. Purpose

This document defines how the engine reviews tests: untested paths, missing edge cases, and — most importantly — test quality rather than coverage percentage alone.

Coverage percentage is an input, not a verdict.

---

# 2. What the Engine Measures

| Metric | Source | Used For |
|---|---|---|
| Line/branch coverage of changed files | Coverage tool | Untested-path detection |
| Changed-line coverage | Diff + coverage | Gate rule G-T1 |
| Assertion density | AST parse | Test quality rubric |
| Mutation score (sampled) | Mutation tool, nightly | Test quality rubric |
| Flake rate | CI history | Test trust score |
| Test file churn | Git history | Duplication detection |

---

# 3. Finding Untested Paths

Procedure:

1. Collect changed production lines from the diff.
2. Map each line to the nearest enclosing function/method.
3. Query coverage data for those functions.
4. Functions with zero covered lines → finding `TEST.UNCOVERED_FUNCTION`.
5. Branch points in covered functions with zero executions → `TEST.UNCOVERED_BRANCH`.
6. New public API with no corresponding test symbol → `TEST.NO_TEST_FOR_API`.

Naming convention matching is used as a hint, never as proof: `UserService.create` is expected near `user_service_test` / `userService.test`.

---

# 4. Missing Edge Cases

The reviewer prompts for these classes per changed function:

- Empty input, null/undefined, single element, maximum size.
- Boundary values (0, 1, -1, MAX_INT, MIN, empty string, whitespace-only).
- Error paths: exception thrown, dependency returns failure, timeout.
- Concurrency: interleaved calls, duplicate submission.
- Idempotency: same request applied twice.
- Permission: unauthorized principal, cross-tenant access.
- Ordering: out-of-order input, unsorted data.
- Persistence: partial write, retry after failure.

Each missing class produces a finding with a concrete suggested test case, not a generic "add more tests."

Example:

```
[AI] MEDIUM TEST.MISSING_EDGE_CASE — src/billing/prorate.ts:58
prorate() handles full periods but no test covers a mid-period start (day 15 of 30).
Suggestion: add case "returns proportional amount for mid-period start" asserting
amount = total * (remaining_days / period_days).
Confidence: 0.81
```

---

# 5. Test Quality Assessment (Not Just Coverage)

A file with 100% coverage and zero meaningful assertions scores poorly.

Quality rubric dimensions (0–5 each, see `07_Scoring_Rubrics_&_Gates.md`):

| Dimension | 0–1 (Weak) | 5 (Strong) |
|---|---|---|
| Assertion strength | Only `expect(x).toBeDefined()` | Asserts behavior, boundaries, and error paths |
| Isolation | Shares DB/network/global state | Hermetic; uses fakes or fixtures |
| Determinism | Flaky >2% in 30 days | Zero flakes in 30 days |
| Specificity | Tests implementation details (private methods) | Tests observable contract only |
| Readability | Names like `test1`, deep nesting | Arrange-Act-Assert, one behavior per test |
| Independence | Order-dependent | Any subset can run alone |

Anti-patterns the reviewer flags:

- **Assertion-free tests** (`test("x", () => { doThing(); })`) → `high`.
- **Snapshot abuse:** snapshots larger than 100 lines or updated without review → `medium`.
- **Sleep-based synchronization** (`time.sleep(2)`) → `medium`, suggest polling/event wait.
- **Test-only production hooks** (`if (NODE_ENV === "test")`) → `high`.
- **Copy-paste test bodies** differing only in data → `medium`, suggest parameterized tests.
- **Over-mocking:** mocks of the system under test itself → `high`.

---

# 6. Gate Rules

| ID | Rule | Mode |
|---|---|---|
| G-T1 | Changed-line coverage ≥ 80% on new production code | Gating (after 30-day precision proven) |
| G-T2 | Zero assertion-free tests introduced | Gating |
| G-T3 | No new test with recorded flake rate > 2% | Gating |
| G-T4 | Public API changes include a test change | Gating |
| G-T5 | Overall project coverage does not decrease by > 1 point | Gating |
| G-T6 | Mutation score ≥ 60% on changed modules (nightly) | Advisory |
| G-T7 | Test quality rubric average ≥ 3.0 | Advisory |

Exemptions require a `# review:skip-test <reason>` comment approved by a code owner.

---

# 7. Untested Path Report Format

```json
{
  "rule_id": "TEST.UNCOVERED_FUNCTION",
  "dimension": "tests",
  "severity": "high",
  "path": "src/billing/prorate.ts",
  "symbol": "prorate",
  "lines": "58-92",
  "message": "New exported function prorate() has no covering test.",
  "suggestion": "Add tests for full period, mid-period start, and zero-remaining cases.",
  "confidence": 0.9
}
```

---

# 8. Running the Review

1. CI produces a coverage report in a machine-readable format (lcov/cobertura/JUnit XML).
2. The engine parses it and aligns symbols to the diff.
3. The AI layer receives: diff, coverage gaps, existing test files for the touched module.
4. The AI layer proposes missing cases and quality findings.
5. Findings are merged into the single findings store.

Nightly full-repository run additionally executes mutation testing on the 20 most-churned modules.

---

# 9. Feedback Into Development

- Findings appear as PR comments; test suggestions are never auto-committed.
- Accepted test suggestions are counted in `12_Metrics_&_Feedback_Loop.md` as `accepted_suggestion_rate`.
- When the same missing edge-case class recurs across three PRs, a permanent rule is added under `13_Regression_Prevention.md`.

---

END OF DOCUMENT
