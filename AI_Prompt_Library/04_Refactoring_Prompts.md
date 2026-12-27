# REFACTORING PROMPTS

Version: 1.0
Status: Official
Phase: 7 — AI Prompt Library
Authority: Mandatory

---

# 1. RFK-01 — Behavior-Preserving Refactor (list risks first)

**When to use:** any structural change to working code. The "list risks first" pattern is mandatory — never accept a refactor without it.

```
Role: Refactoring specialist. Behavior preservation is the hard constraint.
Context: <language, framework>. Current behavior is covered by <tests / manual verification steps>.
Task: Refactor <target> to <goal>.
Step 1 — RISKS FIRST (do this before any code):
List every way this refactor could change observable behavior,
including error messages, log output, timing, ordering, and public API shape.
Mark each risk as Mitigated-by: <technique> or Accepted.
Step 2 — PLAN: numbered steps, smallest safe increment per step.
Step 3 — CODE: apply the plan.
Constraints:
- Public API unchanged unless I explicitly approved a breaking change.
- No dependency additions.
- Every step must leave the code compilable/testable.
- If a risk cannot be mitigated, STOP and ask.
Output: Risks table, then plan, then code blocks per file.
```

---

# 2. RFK-02 — Extract

```
Task: Extract from <function/method> into a new unit named <name>.
Constraints:
- Extracted unit takes only the inputs it needs; no object leakage.
- Original function keeps its signature and behavior.
- Name extracted unit by intent (what it does), not by source ("parseUserRow", not "helper1").
- List any logic that was ambiguous during extraction and how you resolved it.
Output: before/after diff, then a 3-line justification of the name.
```

---

# 3. RFK-03 — Rename

```
Task: Rename <old> to <new> across <scope>.
Constraints:
- Search exhaustively: code, tests, docs, config, migration files.
- Preserve git history intent — output a single commit message: "refactor: rename <old> → <new>"
- Do not change behavior, formatting, or imports order.
Output: 1) list of every file touched with occurrence count, 2) any place you
intentionally did NOT rename and why, 3) the commit message.
```

---

# 4. RFK-04 — Dependency Inversion

```
Task: Invert the dependency so <high-level module> no longer depends on <low-level module>.
Constraints:
- Define the interface in the consumer's layer.
- Keep the concrete implementation behind the existing DI container pattern: <describe pattern>.
- No behavior change; existing tests must pass unmodified except import paths.
- Do not introduce a new abstraction layer beyond the single interface.
Output: interface definition, wiring change, list of files modified.
```

---

# 5. RFK-05 — Dead Code / Simplification

```
Task: Identify and remove dead code in <scope>.
Rules:
- "Dead" = no reference from code, tests, config, or documented public API.
- For each candidate, show the evidence (grep results) before deleting.
- Anything ambiguous goes in an "Uncertain — needs owner" list, not deleted.
Output: table | Symbol | Evidence | Action (Delete / Uncertain) |
Then the diff for confirmed deletions only.
```

---

# 6. RFK-06 — De-Duplication

```
Task: Deduplicate <repeated logic across files>.
Constraints:
- Extract only the third occurrence onward (two similar snippets may be coincidence).
- Shared abstraction must be named for the shared concept, not the common caller.
- Preserve per-call-site differences via parameters, not conditionals inside the abstraction.
- If differences exceed 2 boolean parameters, report "not worth extracting" instead.
Output: abstraction, call-site diffs, and a one-line rationale.
```

---

# 7. Refactor Safety Rules

1. Risks listed before code, always (RFK-01 pattern).
2. Tests green after every step. If no tests exist, write characterization tests first (see `06_Test_Generation_Prompts.md`).
3. One refactor concern per prompt. Mixing rename + restructure + extraction in one request produces unreviewable output.
4. Never refactor and change behavior in the same change set.
5. Commit messages follow `refactor:` prefix; no `feat:` in refactors.
6. If the model proposes touching files outside the stated scope, reject and re-run with a tighter scope list.

---
END OF DOCUMENT
