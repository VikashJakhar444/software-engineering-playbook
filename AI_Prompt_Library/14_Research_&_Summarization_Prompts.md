# RESEARCH & SUMMARIZATION PROMPTS

Version: 1.0
Status: Official
Phase: 7 — AI Prompt Library
Authority: Mandatory

---

# Purpose

Prompts for long-document summarization, comparison, action extraction, and grounded Q&A — minimizing hallucination by forcing source discipline.

---

# 1. Document Summarization Prompt

```
Summarize this document for [audience: executive / engineer / new hire]:

[PASTE DOCUMENT]

Rules:
- Ground every claim in the source. If it's not in the document, don't write it.
- Structure: one-paragraph gist → key points (max5) → decisions/owners if present → what's missing or unclear
- Length: [target]
- Quote exact figures and names — never round or invent
- List open questions the document raises but doesn't answer

End with a confidence note: what a reader might misunderstand from this summary alone.
```

---

# 2. Comparison Prompt

```
Compare these [options/documents]:

[PASTE A] vs [PASTE B] (add more as needed)

Output exactly:
1. Comparison table: criterion | A | B (rows from the source material only)
2. Where they agree
3. Where they genuinely conflict (with both positions quoted)
4. What would make someone choose A vs B
5. Facts in one source missing from the other

Do not declare a winner unless I ask — if I ask, state the recommendation with the criteria that drive it.
```

---

# 3. Action Item Extraction Prompt

```
Extract action items from this transcript/notes:

[PASTE]

Output table: # | Action (verb-first, specific) | Owner (as named; "UNASSIGNED" if absent) | Due date | Source line/context.

Rules:
- Only explicit commitments or obvious obligations — no invented actions
- Mark vague actions as [NEEDS CLARIFICATION: ...]
- Group by owner at the end
- Count decisions made separately: Decision | Who decided | Rationale given
```

---

# 4. Grounded Q&A Prompt

```
Answer questions about the document below. Use ONLY this document.

[PASTE DOCUMENT]

Questions:
1. ...
2. ...

For each answer:
- Answer in ≤3 sentences
- Cite the section/line it comes from
- If the document doesn't contain the answer, reply "NOT IN DOCUMENT" — do not use outside knowledge
- Distinguish fact from inference: mark inferences with [INFERRED]

After the answers, list anything I should have asked but didn't (gaps in my knowledge of this document).
```

---

# 5. "What Am I Missing" Prompt

```
Here is my plan/analysis:

[PASTE]

Critique it adversarially:
1. Assumptions I'm making without evidence (list each)
2. Stakeholders or impacts I haven't considered
3. Failure modes at10× my assumed scale
4. The strongest argument against this plan (steelman)
5. Questions a skeptical reviewer would ask first

Be specific to MY content — generic advice is useless. If something is actually solid, say so briefly so I know what not to touch.
```

---

# 6. Research Synthesis Prompt

```
Synthesize findings from these sources:

[SOURCE1 summary/notes] — [SOURCE2] — [SOURCE3]

Output:
1. Points all sources agree on (high confidence)
2. Points where sources conflict (show both sides)
3. Claims only one source makes (lower confidence — flag it)
4. Gaps none of the sources address
5. Implications for [my decision: ...]

Label confidence per section. Never merge conflicting claims into false consensus.
```

---

# 7. Meeting Prep Prompt

```
Prepare me for this meeting:

Agenda/context: [PASTE]
My position/goal: [state it]
Other attendees: [roles]

Produce:
1. Three bullet brief: what it's about, why it matters, desired outcome
2. Likely objections from each role + my response to each
3. Decisions that must be made in this meeting (vs async)
4. Three questions I should ask
5. The exact closing sentence that gets me a decision or a next step
```

---

# 8. Safety Rules

- "NOT IN DOCUMENT" is a first-class answer — never fill gaps with plausible invention.
- Numbers and names are quoted, not paraphrased, in summaries.
- Conflicting sources stay conflicting; synthesis never fabricates consensus.
- Every summary carries its audience-appropriate length cap.

---

# 9. Quality Checklist

- [ ] Every claim traceable to source
- [ ] Missing info flagged, not invented
- [ ] Action items have owner + due date or explicit UNASSIGNED
- [ ] Comparisons use source-derived criteria only
- [ ] Confidence labeled where sources are thin

---

END OF DOCUMENT
