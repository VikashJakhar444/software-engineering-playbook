# TEST GENERATION PROMPTS

Version: 1.0
Status: Official
Phase: 7 — AI Prompt Library
Authority: Mandatory

---

# 1. TST-01 — Unit Tests

```
Role: Engineer writing unit tests in <LANG> with <FRAMEWORK>.
Task: Write unit tests for <target file/function>.
Constraints:
- Test behavior, not implementation details (no asserting on private state).
- One logical behavior per test; name: `should <behavior> when <condition>`.
- Cover: happy path, every documented edge case, every error branch,
  boundary values (0, 1, -1, empty, max, max+1 where applicable).
- Arrange/Act/Assert or Given/When/Then — state which and follow it.
- Deterministic: no real time, network, randomness, or ordering dependence.
- Mock only at module boundaries; do not mock the unit under test.
- Use existing test utilities from the repo: <list>.
Output: test code in one fenced block, then a coverage table:
| Behavior | Test name | Covered? |
End with: "Uncovered behaviors requiring product input: <list or None>"
```

---

# 2. TST-02 — Edge-Case Hunting

```
Task: Do NOT write tests yet. Enumerate the edge cases for <function/feature>.
Output a table:
| # | Edge case | Input example (concrete values) | Expected behavior | Severity if wrong (High/Med/Low) |
Rules:
- Include: empty/null/undefined, zero and negative, duplicates, unicode,
  very long input, concurrent access, partial failure mid-operation,
  clock boundaries (DST, leap year, month rollover), permission denied.
- Minimum 10 rows. Concrete values only — no "invalid input" placeholders.
Then: "Top 3 to test first: <because one line each>"
```

---

# 3. TST-03 — Integration Tests

```
Task: Write integration tests for <flow>.
Context: test infrastructure available: <db container, test server, fixtures>.
Constraints:
- Exercise the real path (real DB or containerized DB, real HTTP layer).
- Each test sets up its own state; no test depends on another's data.
- Clean up in teardown; assert cleanup ran for destructive operations.
- Assert on externally observable effects (API response + persisted state), not internals.
- Timeouts explicit and justified.
Output: test file + a fixture list + "assumptions about the test environment".
```

---

# 4. TST-04 — End-to-End Tests

```
Task: Write E2E tests for the critical path: <path>.
Constraints:
- Max 8 scenarios; E2E is for critical paths only, not coverage.
- Use role/label-based selectors (getByRole, getByLabel) — no CSS/xpath selectors.
- Each test independent, parallel-safe, and idempotent.
- Seed test data via API/setup helper, not through the UI.
- Explicit waits on conditions, never fixed sleeps.
- One assertion theme per test; failures must point to the broken behavior.
Output: test code + the selector strategy used + known flakiness risks.
```

---

# 5. TST-05 — Mutation Thinking

```
Task: For each function below, propose mutations — small deliberate breaks —
and the test that would kill each.
Output table:
| Function | Mutation (exact code change) | Test that kills it | Currently killed? (Y/N) |
Rules: mutations must be realistic developer mistakes (negated condition,
removed boundary check, swapped args, wrong operator, dropped await).
At least 2 mutations per function. If an existing test does not kill a
mutation, mark it `N` and name the missing test.
```

---

# 6. TST-06 — Coverage Gap Analysis

```
Task: Given the coverage report / file list below, identify the highest-risk gaps.
Output:
1. GAPS: table | File/Function | Uncovered behavior | Risk (why it matters) | Suggested test |
2. RANKING: top 5 by risk (not by line count)
3. NOT WORTH TESTING: things you deliberately excluded and why
Constraints: prioritize error paths and data-integrity logic over getters/setters.
Never suggest tests whose only purpose is to raise a percentage.
```

---

# 7. TST-07 — Characterization Tests (before refactor)

```
Task: Write characterization tests that lock in CURRENT behavior of <target>,
including quirks. Do not fix anything.
Rules: assert what the code actually does today, even if surprising;
annotate surprising assertions with `// QUIRK: current behavior, see RFK-01`.
These tests are the safety net for a refactor — they must fail if behavior changes.
Output: test file + a list of quirks discovered.
```

---

# 8. Test Generation Rules

1. Every bug fix (DBG-*) gets a regression test in the same change.
2. Never generate tests that assert on mock call counts alone as the sole assertion of behavior.
3. Generated tests must run green before merge; a failing generated test means the spec was wrong — fix the prompt or the spec, not the assertion.
4. Prefer fewer, meaningful tests over bulk snapshot tests.
5. Review generated tests for: hidden sleeps, order dependence, global-state leakage, and tests that pass with the implementation deleted (vacuous tests).

---
END OF DOCUMENT
