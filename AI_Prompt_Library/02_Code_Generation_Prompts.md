# CODE GENERATION PROMPTS

Version: 1.0
Status: Official
Phase: 7 — AI Prompt Library
Authority: Mandatory

---

# 1. GEN-01 — Single Function

**When to use:** one function with a clear contract. **Not for:** multi-file features (use GEN-03).

```
Role: Senior <LANG> engineer.
Context: <framework/version>. Existing conventions: <naming, error style, logging>.
Task: Write function <NAME>.
Contract:
- Input: <types/shapes, with example values>
- Output: <type, example>
- Errors: <what throws / returns>
Constraints:
- Only the function. No file paths, no imports unless required.
- Follow the existing style in <reference snippet>.
- No comments except for non-obvious invariants.
- Handle: <edge cases list>.
Output format: one fenced code block, then a 3-bullet "edge cases handled" list.
Input: <reference code, if any>
```

---

# 2. GEN-02 — Test-First (TDD Style)

**When to use:** before implementing; produces the test suite first.

```
Role: TDD practitioner in <LANG> using <TEST_FRAMEWORK>.
Task: Write failing tests for the following specification. Do NOT write implementation code.
Spec: <behavior list>
Constraints:
- One test per behavior; name tests `should <behavior> when <condition>`.
- Cover: happy path, each edge case, each error condition.
- Use only <TEST_FRAMEWORK> APIs already present in the repo (see snippet).
- Tests must be deterministic: no sleeps, no real network, no real clock.
- Mock only at the boundary described: <boundary>.
Output: test file content in one fenced block, followed by a table
| # | Behavior | Test name | Expected result |
Then stop. I will ask for the implementation after the tests run.
```

---

# 3. GEN-03 — Module / Feature Scaffold

**When to use:** new feature across several files.

```
Role: Senior <LANG> engineer on a <ARCHITECTURE> codebase.
Context: <repo layout, key conventions, DI approach, error/type conventions>.
Task: Scaffold feature <NAME>.
Requirements:
1. <capability 1>
2. <capability 2>
3. <capability 3>
Constraints:
- Create only these files: <explicit list, or "propose the file list first and wait for approval">
- Reuse existing utilities: <list, e.g., `src/lib/http.ts`, `src/lib/logger.ts>`.
- No new dependencies without stating the exact package and version.
- Every exported symbol gets a one-line doc comment.
Output format:
1. File tree (proposed)
2. WAIT — stop for my approval
After approval: one fenced block per file, path as the block header comment.
```

---

# 4. GEN-04 — Explain Then Code

**When to use:** non-trivial logic where you need to verify the approach before accepting code.

```
Task: In 2 sections:

SECTION A — EXPLANATION (max 150 words)
Explain the algorithm/approach you will use, its complexity,
and one alternative you rejected and why.

SECTION B — CODE
Only after the explanation is correct, write the code.

Constraints: if the requirements are ambiguous, list the ambiguities
in Section A and make the least-surprising assumption, flagged with `// ASSUMPTION:`.
```

---

# 5. GEN-05 — Language Conventions Enforcement

Attach this block to any generation prompt:

```
Language conventions (mandatory):
- <LANG> <VERSION>
- Formatting: <tool, e.g., black/ruff/prettier> — output must be already-formatted
- Naming: <rules, e.g., camelCase functions, PascalCase types, snake_case files>
- Errors: <pattern, e.g., Result<T,E>, or typed exceptions>
- Imports: <grouping/order rule>
- Never: <banned patterns, e.g., any, eval, console.log in prod>
```

---

# 6. GEN-06 — Boilerplate / Config

```
Task: Generate <artifact> for <stack>.
Inputs: <runtime version, package manager, existing config snippets>
Constraints:
- Minimal viable config; comment each non-obvious option with one line.
- State the exact command to install any new dependency.
- Output: one fenced block per file, preceded by `# <relative path>`.
- End with "Verification: <command to run to prove it works>".
```

---

# 7. Generation Rules (all GEN prompts)

1. Never accept generated code that imports an unseen dependency — verify it exists first.
2. Always run the project's linter/typechecker on output before committing.
3. Require edge-case listing: a function without stated edge cases is incomplete.
4. Prefer "explain then code" for anything touching money, auth, concurrency, or data deletion.
5. If the model asks clarifying questions, answer them; do not let it assume on security-sensitive code.

---
END OF DOCUMENT
