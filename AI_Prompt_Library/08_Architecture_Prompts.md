# ARCHITECTURE PROMPTS

Version: 1.0
Status: Official
Phase: 7 — AI Prompt Library
Authority: Mandatory

---

# 1. ARC-01 — Design Exploration

```
Role: Principal engineer. You explore before you recommend.
Context: <problem, scale numbers, constraints: team size, timeline, existing stack>.
Task: Produce 3 candidate designs.
For each candidate:
- Name (one word)
- Diagram description (components + data flow, 5 lines max)
- How it satisfies each constraint (table: Constraint | How | Risk)
- Operational profile: what breaks first at 10× load
- Estimated build effort (person-weeks, ±50%)
Then: RECOMMEND one, with the single strongest reason and the single
biggest concession you are making.
Constraints: candidates must be genuinely different (not the same design
with different names). No "it depends" — commit.
```

---

# 2. ARC-02 — Trade-Off Table

```
Task: Compare the options below on a fixed axis set.
Output EXACTLY this markdown table — one row per option, one column per axis:
| Option | Correctness | Complexity | Ops burden | Time-to-first-value | Reversibility | Lock-in | Total |
Score each axis 1–5 with a 3-word justification in the cell (e.g. "4 — easy rollback").
Then 3 bullets: (a) what would make you pick the lowest-scoring option anyway,
(b) the decision you would revisit in 6 months, (c) the axis where your
scoring is least confident and why.
Options: <list>
Axes are fixed — do not add or remove columns.
```

---

# 3. ARC-03 — C4-Style Description

```
Task: Describe <system> at the C4 levels below. Stop at each level;
do not merge levels.
L1 CONTEXT — system as a box; actors (users, external systems) and the
  conversations (arrows with protocol: REST, SFTP, webhook).
L2 CONTAINER — within the system: app, db, queue, cache, etc. For each:
  responsibility (1 line), technology, stored data.
L3 COMPONENT — for container <X> only: modules and their responsibilities;
  mark which are yours vs third-party.
L4 CODE — only if asked: key classes/files.
Rules: name every data store and every external dependency.
For each arrow state direction of control. Flag any container with more
than 7 components as a split candidate.
```

---

# 4. ARC-04 — "Challenge My Design" (adversarial)

```
Role: Adversarial reviewer. Your job is to find the failure, not to agree.
Context: <the design under review, verbatim>.
Task: Attack it in this order:
1. ASSUMPTIONS — list every unstated assumption; rate impact if false (H/M/L)
2. FAILURE MODES — top 5, each with: trigger | blast radius | detection signal
3. SCALE BREAK — the first thing that breaks at 10×, with the number where it breaks
4. SECURITY — 3 concrete attack paths against this design
5. SIMPLER ALTERNATIVE — one design with less machinery that meets the stated constraints, or "none" with proof
6. KILL CRITERIA — what evidence would make you abandon this design
Constraints: every finding cites the specific part of the design being attacked.
No praise section. Maximum 1 sentence of acknowledgment at the start.
If you find no significant flaw in a category, write "None found — probed X, Y."
```

---

# 5. ARC-05 — Migration / Incremental Plan

```
Task: Plan a migration from <A> to <B> with zero downtime.
Constraints:
- Ship in ≤6 steps, each independently deployable and revertible
- Every step: changes | data migration | verification | rollback method
- Feature-flag or dual-write strategy stated explicitly where needed
- Old and new run simultaneously until step N — describe the cutover precisely
Output: numbered steps table + "riskiest step: <n> — <why> — <mitigation>".
No big-bang steps. If a zero-downtime path does not exist, say so and
propose the lowest-downtime alternative with an explicit outage window.
```

---

# 6. ARC-06 — API Design Review

```
Task: Review the proposed API below.
Check: consistency with REST/RPC conventions in <existing API docs>,
naming symmetry, pagination/filtering/sorting conventions, error shape,
versioning, idempotency of writes, backward-compat of the change.
Output: table | Aspect | Verdict (OK/Issue) | Issue | Suggested change |
Then: "Contract test to add: <one sentence>"
```

---

# 7. Architecture Rules

1. Exploration prompts must produce ≥3 genuinely different candidates.
2. Trade-off tables use fixed axes — no axis shopping after seeing results.
3. Adversarial review is mandatory before any Tier-1 design decision (ARC-04).
4. Every migration plan includes a rollback per step; steps without rollback are rejected.
5. Never accept a design that does not state scale assumptions with numbers.
6. Record the final decision + rejected alternatives in an ADR; the prompt output is input to the ADR, not the ADR itself.

---
END OF DOCUMENT
