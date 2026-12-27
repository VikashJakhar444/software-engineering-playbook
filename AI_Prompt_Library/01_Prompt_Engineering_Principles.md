# PROMPT ENGINEERING PRINCIPLES

Version: 1.0
Status: Official
Phase: 7 — AI Prompt Library
Authority: Mandatory

---

# 1. Specificity

Vague prompts produce vague code. Replace every general term with a concrete one.

| Vague | Specific |
|---|---|
| "Write a function to parse dates" | "Write a TypeScript function `parseIsoDate(s: string): Date \| null` that accepts ISO-8601 with optional timezone offset and returns null on invalid input" |
| "Make it faster" | "Reduce p95 latency of `getOrders` from 800ms to under 200ms; the query runs on a 12M-row table" |
| "Add error handling" | "Catch `PgError` codes 23505 and 23503; map to HTTP 409 and 422 respectively; log with `logger.warn` including `requestId`" |

Rules:

- Always name: language, framework, file paths, function names, versions.
- State the input shape and the output shape explicitly.
- State what "done" looks like — a runnable snippet, a passing test, a specific format.
- Never write "appropriate", "best practice", or "clean" without defining them for the task.

---

# 2. Examples / Few-Shot

One good example is worth three paragraphs of description. Use few-shot when:

- The output format is non-obvious (JSON schema, table columns, log format).
- The desired style differs from the model's default (comment density, naming).
- Consistency across many calls matters (bulk generation).

Structure:

```
Task: ...
Input: ...
Expected output:
<one complete example>

Now produce the same for:
Input: ...
```

Rules:

- Examples must be correct and representative — the model will copy their mistakes.
- Give 1 example for format; 2–3 for style variation; never more than 3 (diminishing returns, token cost).
- Show a negative example ("Not this: ... Because: ...") when a specific failure mode is common.

---

# 3. Step-by-Step

Chain-of-thought improves correctness for multi-step tasks. Request it explicitly:

```
Before writing any code:
1. Restate the requirement in one sentence.
2. List edge cases you will handle.
3. State your approach in 3 bullets.
4. Then write the code.
```

Use step-by-step for: debugging, refactors, algorithm design, SQL query building, security analysis.
Skip it for: simple lookups, format conversion, single-line edits — it wastes tokens.

---

# 4. Temperature & Verbosity Control

These are model parameters, but their effects must be managed in prompt text too:

| Setting | Guidance |
|---|---|
| Temperature 0–0.2 | Code, SQL, refactors, deterministic extraction — **default for all engineering prompts** |
| Temperature 0.4–0.7 | Brainstorming, naming, PRD drafts — pair with "give 3 options" |
| Max tokens | Always cap output; state the cap in the prompt ("≤ 200 words") |
| Verbosity in prompt | "Answer in ≤ 5 bullets", "Show only the changed lines", "No preamble, no summary" |

Prompt-level verbosity controls (use these; they work regardless of model):

- "No explanations. Code only."
- "One sentence per finding."
- "Skip restating the question."
- "Output only the JSON object, no markdown fences."

---

# 5. Avoiding Ambiguity

- **Define pronouns**: never "it" when two nouns are in scope.
- **Enumerate choices**: `variant: 'a' | 'b' | 'c'` instead of "choose an appropriate variant".
- **Resolve conflicts explicitly**: "If the linter and this instruction conflict, follow the instruction and note the conflict."
- **State defaults**: "If not specified, use X."
- **State unknowns**: "If you cannot determine Y from the input, output `UNKNOWN` for Y — do not infer."
- **Disambiguate scope**: "Only modify files under `src/billing/`. Do not touch tests."

Ambiguity checklist — ask of every prompt: *Could two competent engineers interpret this differently?* If yes, rewrite.

---

# 6. Iteration Method

Do not rewrite from scratch. Diagnose first:

1. **Classify the failure**: wrong content, wrong format, wrong scope, missing detail, hallucinated detail.
2. **Fix the smallest part**: add the missing constraint, tighten the output schema, add one example.
3. **Re-run the same input** to isolate the change's effect.
4. **Re-run 2 other golden inputs** to check you didn't break anything.
5. **Record the change** with a version bump in the prompt header.

Common failure → fix mapping:

| Failure | Fix |
|---|---|
| Output includes preamble/summaries | Add "No preamble. Start with the output." |
| Model guesses missing facts | Add "If unknown, say UNKNOWN. Do not infer." |
| Format drifts | Add a complete example + "Output exactly this schema." |
| Scope creep (touches extra files) | Add "Modify only: <list>. Report anything else as observations only." |
| Too verbose | Add a hard cap: "≤ 150 words" or "≤ 10 bullet points" |
| Misses edge cases | Add "List edge cases before the answer" (step-by-step) |
| Invents APIs | Add "Use only APIs present in the provided code. Flag any API you need but cannot see." |

---

# 7. Meta-Rule

Every prompt edit is a change to production code: review it, test it against the golden set, bump the version, record the rationale. Untracked prompt edits are regressions waiting to happen.

---
END OF DOCUMENT
