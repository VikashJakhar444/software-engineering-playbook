# PRODUCT & PRD PROMPTS

Version: 1.0
Status: Official
Phase: 7 — AI Prompt Library
Authority: Mandatory

---

# Purpose

Prompts for user stories, acceptance criteria, PRD drafting, scope cutting, and edge-case enumeration — producing artifacts ready for refinement, not vague aspiration.

---

# 1. PRD Drafting Prompt

```
Draft a PRD for: [feature idea in one paragraph].

Context:
- Product: [what it is, for whom]
- Stage: [0→1 / growth / enterprise]
- Constraints: [deadline, team size, tech limits]
- Known non-goals: [if any]

Structure exactly as:
1. Problem statement (user's words, not solution)
2. Goals (measurable) and Non-goals
3. Target users (2–3 personas with jobs-to-be-done)
4. User stories (As a / I want / So that) — prioritized
5. Functional requirements (FR-001 style IDs, MoSCoW priority)
6. Non-functional requirements (performance, security, accessibility, scale)
7. Success metrics (baseline → target)
8. Assumptions & risks
9. Open questions
10. Out of scope

Flag every assumption you had to make with [ASSUMPTION: ...] so I can correct them.
```

---

# 2. Acceptance Criteria Prompt

```
Write acceptance criteria for this story:

[STORY]

Format: Given/When/Then, one scenario per line.
Include:
- Happy path
- Each validation failure (with the exact error behavior)
- Authorization failure (unauthorized user attempts it)
- Empty/initial state
- Concurrent/duplicate submission behavior
- Relevant edge cases from my list: [paste or say "derive them"]

Number each scenario (AC-01, AC-02...). Mark any that require a product decision as [NEEDS DECISION].
No scenario may be ambiguous enough that two testers would verify it differently.
```

---

# 3. Edge Case Enumeration Prompt

```
Enumerate edge cases for: [feature description].

Dimensions to cover:
1. Data: empty, null, max-length, unicode/emoji, zero, negative, duplicate, out-of-order
2. Time: timezone boundaries, DST, leap day, expired states, clock skew
3. Concurrency: double-click, duplicate submit, race between two users
4. State: first-run, last-item, already-completed, partially-failed
5. Network: offline, slow, retry after ambiguous failure (did it commit?)
6. Permission: viewer/editor/admin, cross-tenant, revoked-mid-session
7. Scale: one row vs one million rows in this view

Output table: # | Case | Why it matters | Expected behavior | Test type (unit/e2e/manual).
Drop cases that are physically impossible in this system — justify inclusion for each kept.
```

---

# 4. Scope Cutting Prompt

```
This feature won't fit the deadline:

[PASTE feature list / PRD section] — deadline [date], team [size]

Cut options ranked:
1. What ships in v1 (the smallest coherent value slice) — justify each inclusion with the metric it moves
2. What moves to v1.1 with size estimate
3. What is dropped entirely (and what risk that accepts)
4. What can be faked/automated manually for launch (concierge MVP)

Output: a proposed cut with one-paragraph rationale, plus the top2 risks of this cut.
Prefer cutting breadth over quality — a smaller finished thing beats a bigger broken thing.
```

---

# 5. User Story Workshop Prompt

```
Turn this theme into user stories:

THEME: [e.g., "reporting for admins"]

Rules:
- Each story delivers value a user can demo
- Vertical slices (not "add API" / "build UI" as separate stories)
- Include the non-user actors (admin, system, integrator) where relevant
- Tag each: risk (high/medium/low), size (S/M/L), dependency

Output: story list with acceptance-criteria one-liners, then identify the riskiest story to validate first and why.
```

---

# 6. Success Metrics Prompt

```
Propose success metrics for: [feature/PRD].

For each metric:
- Name and precise definition (numerator/denominator, time window)
- Baseline (current value or "unknown — instrument first")
- Target and timeframe
- Guardrail metric (what must NOT get worse)
- Instrumentation needed (events to emit, exact event names/properties)

Reject vanity metrics explicitly — list any I suggested that you would not use and why.
Include a "did it fail?" kill criterion: the metric threshold at which we iterate or stop.
```

---

# 7. Requirements Review Prompt

```
Review this requirements doc for defects:

[PASTE PRD/spec]

Find:
1. Ambiguities (two reasonable testers would disagree)
2. Missing non-functional requirements (perf, security, a11y, locale)
3. Missing edge cases (empty, permission, concurrency)
4. Contradictions between sections
5. Requirements without acceptance criteria
6. Assumptions stated as facts
7. Missing metrics or unmeasurable goals

Output: issue | location | why it matters | suggested rewrite.
Severity: BLOCKER / SHOULD-FIX / NIT.
```

---

# 8. Safety Rules

- Never invent user research — [ASSUMPTION] tags are mandatory for invented needs.
- Metrics must be definable and instrumentable; reject "increase engagement".
- Stories without demoable value get rewritten or cut.
- Every prompt preserves non-goals — scope creep starts by ignoring them.

---

# 9. Quality Checklist

- [ ] PRDs carry measurable goals + non-goals
- [ ] Acceptance criteria are Given/When/Then numbered
- [ ] Edge cases tabled with expected behavior
- [ ] Cuts produce a coherent v1, not a pile of fragments
- [ ] Every metric has definition, baseline, target, guardrail

---

END OF DOCUMENT
