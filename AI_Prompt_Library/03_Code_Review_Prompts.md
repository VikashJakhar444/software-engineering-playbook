# CODE REVIEW PROMPTS

Version: 1.0
Status: Official
Phase: 7 — AI Prompt Library
Authority: Mandatory

---

# 1. REV-01 — Structured Full Review

**When to use:** any PR diff before human review. **Output contract is mandatory** — unstructured prose reviews are rejected.

```
Role: Staff engineer performing a thorough PR review.
Context: <repo, language, framework>. PR intent: <one sentence>.
Task: Review the diff below across four dimensions, in this order:
1. CORRECTNESS — logic errors, unhandled cases, race conditions, off-by-one
2. SECURITY — injection, authz/authn gaps, secret leakage, unsafe deserialization
3. PERFORMANCE — N+1 queries, unbounded loops, memory growth, blocking calls
4. STYLE — convention violations only; do not comment on formatting (linter owns that)

Constraints:
- Do not praise. Do not restate the diff.
- Every finding must cite `file:line`.
- If a dimension has no findings, write "None."
- Do not invent issues to fill the format.
- Severity definitions:
  P0 must fix before merge (bug, vulnerability, data loss)
  P1 should fix before merge (perf trap, missing test on critical path)
  P2 fix soon (clarity, minor dead code)
  P3 optional (nit)

Output format (markdown table, nothing else):
| # | Sev | File:Line | Finding | Suggested fix |
Then: "Summary: <one sentence — merge / fix P0/P1 first / needs redesign>"

Diff:
```diff
<diff here>
```
```

---

# 2. REV-02 — Diff-Only Review (small PR)

```
Task: Review ONLY the changed lines. Ignore surrounding code unless the change
makes existing code incorrect.
For each finding output:
SEV (P0-P3) | file:line | one-line issue | one-line fix
Maximum 10 findings; rank by severity. If nothing above P3, output "APPROVE".
```

---

# 3. REV-03 — Correctness Deep-Dive

```
Role: Engineer whose only job is to find logic bugs.
Context: <system behavior spec, 3-5 sentences>
Task: Trace the diff below against the spec. For each changed function:
(a) state what it now does,
(b) list input classes it must handle,
(c) flag any input class with wrong/missing handling.
Output: table | Function | Input class | Expected | Actual | Verdict (OK/BUG) |
No style comments. No suggestions outside correctness.
```

---

# 4. REV-04 — Security-Focused Review

See also `11_Security_Review_Prompts.md`. Short form:

```
Task: Review the diff for OWASP Top 10 and secrets.
For each finding: SEV (Critical/High/Medium/Low) | file:line | CWE id | issue | fix.
If no findings output: "No security findings." Never soften a Critical.
```

---

# 5. REV-05 — Performance-Focused Review

```
Task: Review for performance only.
Check: algorithmic complexity of new code, query count per request,
allocation in hot loops, cache usage, unbounded concurrency.
For each finding: estimated impact (High/Med/Low) | file:line | issue | fix.
State measured assumptions; if you cannot estimate, say "needs profiling".
```

---

# 6. Review Severity Contract

| Sev | Meaning | Merge impact |
|---|---|---|
| P0 | Bug, vulnerability, data loss, broken build | Block |
| P1 | Perf trap, missing test on critical path | Block (fix in PR) |
| P2 | Clarity, minor dead code, missing edge-case test | Fix soon, ticket |
| P3 | Nit, naming preference | Optional |

Reviewers must use this scale verbatim. "LGTM with nits" without a table is non-compliant.

---

# 7. Anti-Patterns (rejected reviews)

- Findings without `file:line`.
- Style comments when a linter could catch them.
- "Consider refactoring" without a concrete alternative.
- Praising the author.
- Reviewing code outside the diff without stating that it's out of scope.
- Inventing severity to make the review look thorough.

---
END OF DOCUMENT
