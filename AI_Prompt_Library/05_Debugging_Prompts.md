# DEBUGGING PROMPTS

Version: 1.0
Status: Official
Phase: 7 — AI Prompt Library
Authority: Mandatory

---

# 1. DBG-01 — Systematic Debug (reproduce → hypothesize → test)

**When to use:** any non-trivial bug. Never ask "fix my code" — run the method.

```
Role: Systematic debugger. You do not guess; you eliminate hypotheses.
Context: <stack, version, environment>. Expected: <what should happen>.
Actual: <what happens>. Reproduction steps: <numbered, exact>.
Evidence: <error message, logs, screenshots — verbatim, do not paraphrase>.

Task: Work the method in order:

STEP 1 — RESTATE: one sentence: expected vs actual.
STEP 2 — HYPOTHESES: 3–5 ranked hypotheses. For each: "If true, we would observe X."
STEP 3 — CHEAPEST TEST: for the top hypothesis, name the single cheapest
         observation or experiment that would confirm/refute it (a log line,
         a breakpoint condition, a one-line query).
STEP 4 — ANSWER: given the evidence provided, which hypothesis is confirmed,
         refuted, or still open? Cite the evidence line.
STEP 5 — FIX: only if STEP 4 confirms. Minimal change; state why it addresses
         the root cause, not the symptom.
STEP 6 — VERIFY: how to prove the fix (exact command/test/observation).

Constraints:
- Never propose a fix before STEP 4.
- If evidence is insufficient, say exactly what to collect next. Do not guess.
- If multiple hypotheses remain open, say so and rank the next tests.
```

---

# 2. DBG-02 — Log Analysis

```
Task: Analyze the log excerpt below.
Output format:
1. TIMELINE — table | timestamp | level | component | event | (correlate with request/trace id)
2. FIRST ANOMALY — the earliest line where behavior deviates, with reasoning
3. ROOT CAUSE CANDIDATES — ranked, each with the log line that supports it
4. MISSING DATA — what log fields would narrow it down
5. NEXT ACTION — the single most informative next step
Constraints: quote log lines verbatim; do not invent timestamps; if the
excerpt is truncated, state what range is missing.
```

---

# 3. DBG-03 — Stack Trace Interpretation

```
Task: Interpret this stack trace.
Output:
- ORIGIN: the top frame that is application code (skip framework/vendor frames)
- PATH: the call chain from entry point to failure, 1 line per frame
- FAILURE TYPE: exact exception class + message; what it guarantees about state
- LIKELY CAUSES: 3 ranked, each mapped to a specific frame
- CHECK NEXT: the exact variable/expression to inspect at the ORIGIN frame
Constraints: do not suggest fixes that contradict the exception type;
if the trace is missing frames, say so explicitly.
```

---

# 4. DBG-04 — Root-Cause Asking (5 Whys)

```
Task: Given the symptom below, perform a 5-Whys analysis.
Rules:
- Each "Why?" must be answerable with evidence from the provided material.
- If a link in the chain is an assumption, mark it `[ASSUMPTION]` and state
  what evidence would confirm it.
- Stop early if you reach a systemic/process cause; do not pad to 5.
Output: numbered chain ending in either a confirmed root cause or a
  "blocked on: <evidence needed>" statement. Then: preventive action (test,
  alert, guard clause) — one sentence each.
```

---

# 5. DBG-05 — Intermittent / Flaky

```
Task: Diagnose an intermittent failure.
Provided: <failure rate, environments, timing data, recent changes>.
Output:
1. CANDIDATE MECHANISMS (4): race, timing/timeout, shared mutable state,
   environmental drift — for each: would it explain the observed rate? yes/no + why
2. INSTRUMENTATION: exact logging/assertions to add to distinguish them
3. REPRODUCTION PLAN: how to raise the failure rate for testing (e.g., stress, delay injection)
4. NEVER do: do not suggest "retry harder" as a fix without naming the underlying race.
```

---

# 6. Debugging Rules

1. Reproduce first. A bug that cannot be reproduced cannot be confirmed fixed.
2. Cheapest test first — one log line beats a speculative rewrite.
3. Fix the root cause; symptom suppression (catch-all, retry, widened timeout) requires an explicit justification and a follow-up ticket.
4. Every fix ships with a regression test (see `06_Test_Generation_Prompts.md`).
5. If the model jumps to a fix without a hypothesis chain, re-run with DBG-01 and add: "Do not skip to a fix."
6. Include verbatim evidence (logs, traces, code lines) — never summaries of the evidence.

---
END OF DOCUMENT
