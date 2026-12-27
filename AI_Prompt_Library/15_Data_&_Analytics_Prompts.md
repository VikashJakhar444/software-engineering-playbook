# DATA & ANALYTICS PROMPTS

Version: 1.0
Status: Official
Phase: 7 — AI Prompt Library
Authority: Mandatory

---

# Purpose

Prompts for SQL generation, metric definition, dashboard specs, anomaly explanation, and experiment design — with anti-pattern guards against ambiguous metrics and unverifiable claims.

---

# 1. SQL-From-Question Prompt

```
Translate this question into SQL:

QUESTION: [plain language business question]
SCHEMA: [tables + columns]
DIALECT: [PostgreSQL / BigQuery / etc.]
TIME ZONE for "day": [specify — e.g., UTC vs business tz]

Requirements:
1. Exact SQL with comments on each CTE
2. State assumptions about grain (one row per what?) and time window
3. Handle NULLs explicitly where they change the answer
4. If the question is ambiguous, list the ambiguities FIRST and give SQL for the most likely interpretation, labeled as such
5. Provide a one-row sample of what the result columns mean
```

---

# 2. Metric Definition Prompt

```
Define this metric rigorously: [metric name, e.g., "active users", "conversion rate"]

Produce:
1. Name (unique, not colliding with existing metrics)
2. Plain-language definition
3. Exact formula (numerator, denominator, filters, grain)
4. Inclusions/exclusions (bots? internal accounts? refunded orders?)
5. Time semantics (event time vs processing time; rolling vs calendar)
6. Owner and the decision it supports
7. Known gaming vectors (how this metric can be inflated without real value)
8. Instrumentation required (events + properties)

If the metric as stated is gameable, say so and propose the harder-to-game version alongside.
```

---

# 3. Dashboard Spec Prompt

```
Spec a dashboard for: [audience + decision it supports]

[PASTE available tables/metrics if known]

Output:
1. Layout: chart list with type (line/bar/table/single-stat), one per decision question
2. For each chart: metric, breakdown dimensions, time range default, filters
3. Definitions footer (link to metric registry entries)
4. Alert thresholds if any (with rationale)
5. What deliberately is NOT on the dashboard (avoid vanity clutter)

Every chart must answer a question someone would act on. Cut charts that don't.
```

---

# 4. Anomaly Explanation Prompt

```
Explain this metric anomaly:

Metric: [name]
What happened: [spike/drop at TIME, magnitude]
Context: [deploy? campaign? holiday? none known]

Data available: [paste time series or describe]

Reasoning steps:
1. Rule out artifact: tracking change, deploy, backfill, timezone boundary — what to check first
2. Segment breakdown: which dimension (device/region/plan/traffic source) drives it — ask for the query to run
3. Correlated metrics that should have moved with it — did they?
4. Most likely causes ranked with the evidence each needs
5. The two queries to run next

Do not conclude a cause without the confirming segment data — output hypotheses with verification steps.
```

---

# 5. A/B Test Design Prompt

```
Design an experiment for: [hypothesis]

[PASTE context: feature, metric of interest, baseline values]

Output:
1. Hypothesis (falsifiable, with expected direction and magnitude)
2. Primary metric + guardrails (must-not-worse metrics)
3. Randomization unit (user/session/cookie) and why
4. Sample size reasoning: baseline, MDE, power — state the formula/tool used (or flag "run stats calculator: [tool]")
5. Minimum duration (include full weekly cycles; avoid peeking)
6. Segments checked only if pre-registered (no post-hoc slicing)
7. Decision rule: ship / iterate / kill thresholds set BEFORE launch
8. Risks: novelty effects, sample ratio mismatch checks, metric lag

If baseline data is missing, make instrumentation step0 — do not fake the numbers.
```

---

# 6. Data Quality Check Prompt

```
Sanity-check this dataset/query result:

[PASTE sample rows, row counts, or query]

Check:
1. Duplicates: grain assumption vs actual (COUNT vs COUNT DISTINCT on key)
2. Null rates per critical column — flag >expected
3. Range/enum violations (negative ages, future dates, out-of-list values)
4. Referential gaps (orphans vs parent tables)
5. Time coverage gaps (missing days/hours in a series)
6. Late-arriving data risk (is event_time trustworthy?)

Output: check | expected | actual | verdict | fix query.
Fail any check that would silently change a business number.
```

---

# 7. Anti-Pattern Guards

- "Conversion rate" without defining the denominator — always blocked until specified.
- Metrics without an owner — blocked.
- Dashboards with more than12 charts — demand cuts with justification per chart.
- Correlation claims without a segmentation query — labeled hypothesis only.

---

# 8. Quality Checklist

- [ ] Every metric has numerator, denominator, filters, grain
- [ ] Anomaly explanations end with verification queries, not guesses
- [ ] Experiments have pre-registered decision rules
- [ ] Data checks run before any number reaches a slide
- [ ] Dashboard charts map to decisions, not decoration

---

END OF DOCUMENT
