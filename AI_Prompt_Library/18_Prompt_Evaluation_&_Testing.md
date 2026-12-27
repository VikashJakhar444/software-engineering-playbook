# PROMPT EVALUATION & TESTING

Version: 1.0
Status: Official
Phase: 7 — AI Prompt Library
Authority: Mandatory

---

# Purpose

Treat prompts like code: versioned, tested against a golden set, and regression-checked — so improvements are measured, not felt.

---

# 1. Why Test Prompts

A prompt edit that "seems better" can silently regress twenty other outputs. Without a test set, prompt tuning is vibes engineering. With one, every change has evidence.

---

# 2. Golden Set Design

Build a golden set of10–50 cases per prompt family:

- **Cover the shape of real work**: happy path, ambiguous input, adversarial input, empty input, oversized input, domain edge case.
- **Each case contains**: input, expected properties of a good answer, and hard requirements (must include X, must not include Y).
- **Score rubric per case**: binary requirements + a0–2 quality score (0=unusable,1=usable with edits,2=shippable as-is).
- **Freeze versions**: golden set entries are immutable; new cases are added, old ones not edited to match current output.

---

# 3. Test Run Procedure

1. Run the prompt against every golden case (same model, same settings, temperature noted).
2. Score automatically where possible (regex/JSON schema checks), manually for quality.
3. Record: pass rate, mean quality, failure list.
4. Compare to the previous prompt version's results (stored in the results table).

A change ships only if pass rate does not drop and quality improves or holds. Any hard-requirement failure blocks.

---

# 4. Regression Triggers

Re-run the golden set when:

- The prompt text changes (any edit).
- The model version changes.
- The underlying tool/schema/API the prompt references changes.
- A real-world failure reveals a gap → add a golden case FIRST, confirm it fails, then fix the prompt.

---

# 5. Results Table (per prompt version)

| Version | Date | Pass rate | Mean quality | Failed cases | Notes |
|---|---|---|---|---|---|
| v1.0 | ... | ... | ... | ... | baseline |
| v1.1 | ... | ... | ... | ... | added format constraint |

Store beside the prompt file. A prompt without a results row is untested — label it experimental.

---

# 6. A/B Comparing Prompts

When two candidate versions exist:

- Run both against the full golden set — never compare on one lucky example.
- Tie-break with5 fresh real-world cases not in the set.
- Prefer the simpler prompt when scores are within noise (complexity costs maintenance).
- Document the winner and archive the loser (do not delete — history explains decisions).

---

# 7. Output Evaluation Checklist (per case)

- [ ] All hard requirements met (format, sections, prohibitions)
- [ ] No invented facts (numbers, names, CVEs, citations)
- [ ] Grounded in the provided inputs
- [ ] Actionable (a competent engineer could execute without guessing)
- [ ] Correct length/audience per spec
- [ ] No secret leakage or PII echo

---

# 8. Failure Taxonomy (classify every failure)

- **Ambiguity failure** — the prompt allowed two readings → tighten wording.
- **Missing context failure** — answer needed input that wasn't provided → fix the context pack.
- **Format failure** — content right, shape wrong → strengthen output schema.
- **Hallucination failure** — invented facts → add grounding constraints + citation demands.
- **Capability failure** — task beyond the model → split the task or change approach.

The taxonomy tells you WHERE to fix: prompt, context, or process.

---

# 9. Anti-Patterns

- Testing only on examples the author already saw the answer to.
- Editing golden cases to make the new prompt pass.
- Claiming improvement without the results table row.
- One-shot testing at temperature>0 — run each case twice before declaring a flake vs a failure.
- Treating pass rate100% as done — refresh the set quarterly with real failures.

---

# 10. Verification

Prompt testing is working when:

- Every production prompt has a version, a golden set, and a results row.
- Regressions are caught before users see them.
- Failure taxonomy entries drive concrete prompt/context/process fixes.
- New team members can run the suite with one command/document reference.

---

END OF DOCUMENT
