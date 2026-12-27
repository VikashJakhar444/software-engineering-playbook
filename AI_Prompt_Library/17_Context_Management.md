# CONTEXT MANAGEMENT

Version: 1.0
Status: Official
Phase: 7 — AI Prompt Library
Authority: Mandatory

---

# Purpose

How to select, pack, and refresh the context given to AI — because output quality is bounded by input quality. Garbage context produces confident garbage.

---

# 1. Core Principle

Context is a budget, not a bucket.

Every token spent on irrelevant material dilutes attention on what matters. The goal is the MINIMUM sufficient context that makes the task unambiguous.

---

# 2. The Context Pack (Standard Template)

Every non-trivial AI task gets a pack with these layers, in order:

1. **Role** — who the AI is acting as (senior security engineer, etc.)
2. **Task** — one imperative sentence: what to produce
3. **Inputs** — only the files/lines/data that the task touches
4. **Constraints** — stack, style, versions, prohibitions
5. **Output format** — exact shape (table, file path, JSON schema)
6. **Verification** — how success is checked

Missing any layer transfers the guesswork to the model.

---

# 3. File Selection Rules

- Include: the target file, its direct imports, its callers if behavior matters, tests covering it.
- Exclude: unrelated modules, generated code, vendored dependencies, lockfiles (unless the task is dependency work).
- Prefer excerpts with line numbers over whole files when the task is local.
- If the task spans files, include a file-tree map (paths only) instead of pasting everything.
- Never paste secrets, tokens, or PII into prompts — redact with placeholders.

Rule of thumb: if removing a file from the prompt would not change a reasonable answer, remove it.

---

# 4. Long-Doc Strategy

When input exceeds comfortable size:

1. Map first — ask for a section-by-section outline before asking analysis questions.
2. Target sections — pull only relevant sections by heading.
3. Chunk with overlap — when processing sequentially, keep10–15% overlap so context isn't lost at boundaries.
4. Keep a running digest — maintain a summary artifact that is re-fed instead of re-reading the whole source.
5. Never assume the model remembers an earlier paste in a long thread — restate critical constraints when they still apply.

---

# 5. Conversation Hygiene

- One task per thread; new task → new thread (stale context contaminates).
- Correct early: if the first answer is off-track, fix the INPUT (ambiguous task, wrong files), not just the output.
- Promote corrections into the prompt: "Use TypeScript strict mode" belongs in constraints, not repeated corrections.
- When a thread grows long, restart with: prior decisions + remaining task — not the entire history.

---

# 6. Decision Memory

Carry a compact "decisions so far" block across sessions:

```
DECIDED:
- PostgreSQL + Prisma (rejected: Mongo — audit needs)
- JWT15min + refresh rotation
- Tailwind v4 tokens per design system
OPEN:
- pagination: cursor vs offset (need access pattern)
BANNED:
- new runtime dependencies without lead approval
```

This prevents re-litigating settled choices and blocks regressions against them.

---

# 7. Context Quality Checklist

Before sending:

- [ ] Task is one sentence, verb-first
- [ ] Every included file would change the answer
- [ ] Stack/version constraints stated
- [ ] Output format specified
- [ ] No secrets/PII
- [ ] Success criteria included
- [ ] Prior decisions restated if this continues earlier work

---

# 8. Anti-Patterns

- Dumping the whole repo "so it has context" — attention dilution, slow, noisy.
- Asking "why is this broken" with only the symptom and no code.
- Mixing refactor + feature + bugfix in one prompt — split them.
- Trusting recall of old pastes in long threads — restate.
- Letting the model invent constraints you never gave (e.g., library versions) — verify versions in inputs.

---

# 9. Verification

Context management is working when:

- Answers reflect YOUR stack and constraints without repetition.
- First answers are on-target more often than not (a quality signal of input clarity).
- No secret ever appears in a prompt (audit your history quarterly).
- Tasks complete in fewer correction rounds than the previous month.

---

END OF DOCUMENT
