# PERFORMANCE PROMPTS

Version: 1.0
Status: Official
Phase: 7 — AI Prompt Library
Authority: Mandatory

---

# Purpose

Prompts for profiling guidance, bundle analysis, render optimization, and query performance — always demand-measure-first, never guess-then-optimize.

---

# 1. Profiling Guidance Prompt

```
This system is slow: [symptom — page load / API latency / CPU / memory].

Context: [stack, where it runs, approximate scale]

Give me a profiling plan:
1. Which tool to use first (and exact command/UI steps) for this stack
2. What metric defines "slow" today (baseline to capture)
3. Top3 hypotheses ranked by likelihood, each with how the profile will confirm/refute
4. The order to investigate (cheapest signal first)
5. What NOT to touch until evidence exists

Output as numbered steps I can execute in one sitting. No optimizations yet — measurement only.
```

---

# 2. Bundle Analysis Prompt

```
Analyze this frontend bundle situation:

[PASTE package.json + build output sizes if available]

Identify:
1. Largest dependencies and what pulls them in (check with: npx vite-bundle-visualizer / webpack-bundle-analyzer)
2. Duplicate or near-duplicate libraries (moment+dayjs, multiple icon libs, two HTTP clients)
3. Code that should be lazy-loaded (routes, heavy widgets, editor/viewer components)
4. Import hygiene issues (importing a whole library for one function — lodash vs lodash-es)
5. Font/image policy issues

Output: item | current cost | action (lazy-load / replace / tree-shake / remove) | estimated savings.
Give the exact dynamic-import snippet for each lazy-load recommendation.
```

---

# 3. Render Optimization Prompt

```
This UI drops frames / re-renders too much:

[PASTE component code + Profiler trace summary if available]

Analyze:
1. Render frequency: what triggers renders (state, context, parent, store)
2. Expensive work inside render (sort/filter/format of large arrays)
3. Layout thrash: DOM reads/writes interleaved, forced reflow
4. List rendering without virtualization beyond [N] items
5. Image/media issues (unsized, no lazy loading, decode on main thread)

For each finding: evidence in the code, expected frame impact, fix with code, and how to verify (Profiler flamegraph before/after).
Order by impact. Include memoization only where profiling justifies it — warn about premature memo costs.
```

---

# 4. API Latency Prompt

```
This endpoint is slow: [endpoint] — p50 [X]ms, p95 [Y]ms, target [Z]ms.

[PASTE handler code + known DB queries]

Break down the latency budget:
1. Estimated time per stage (auth, validation, queries, business logic, serialization, network)
2. Query analysis: N+1, missing indexes, SELECT *, unbounded results, chatty loops
3. Over-fetching / under-batching across service calls
4. Blocking work in the request path (file processing, third-party calls) that should be async
5. Serialization and payload size issues

Output: stage | estimated cost | fix | new expected p95.
Require EXPLAIN evidence for any query-level claim — mark estimates as estimates.
```

---

# 5. Caching Prompt

```
Recommend a caching strategy for: [resource/endpoint]

Characteristics:
- Read/write ratio: [approx]
- Freshness tolerance: [seconds/minutes/none]
- Scale: [requests/sec, data size]
- Existing infrastructure: [Redis / CDN / in-memory / none]

Specify:
1. What to cache (exact key design with tenant/user scoping)
2. Where (browser, CDN, app, DB) and TTL per layer
3. Invalidation strategy (event-based vs TTL vs manual) with the failure mode each handles
4. Stampede protection if hot keys
5. What must NOT be cached and why (permissions, PII, financial data)

Include the failure scenario: "cache is down / stale — what does the user see?"
```

---

# 6. Database Performance Prompt

```
Slow query / DB load issue:

[PASTE query or slow-log excerpt + table sizes + indexes]

Required output:
1. EXPLAIN/EXPLAIN ANALYZE interpretation (if provided; if not, say what to run first)
2. Index recommendation with exact CREATE INDEX + which query pattern it serves + write cost note
3. Query rewrite if the plan is inherently bad (subquery → JOIN, pagination strategy, aggregate window)
4. Whether this is a schema design problem at this scale (denormalize? partition? read replica?)

Never recommend an index without naming the query it accelerates.
```

---

# 7. Load & Capacity Prompt

```
Plan a load test for: [system] at [target] concurrent users / [X] rps.

Include:
1. Tool choice (k6/JMeter/Locust — match to stack) with the exact scenario script skeleton
2. Ramp pattern and steady-state duration
3. Metrics to watch (latency percentiles, error rate, CPU/mem, DB connections, queue depth)
4. Saturation point definition — what breaks first and its warning signal
5. Pass/fail criteria tied to SLOs

Output the runnable script skeleton plus a results-interpretation table.
```

---

# 8. Safety Rules

- Never optimize without a baseline measurement — refuse prompts that skip it.
- Every claim of improvement includes how it will be verified (metric, tool, before/after).
- Distinguish estimates from measurements explicitly.
- Premature micro-optimization is called out and deferred.

---

# 9. Quality Checklist

- [ ] Baseline demanded before any fix
- [ ] Fixes carry verification method
- [ ] Query claims require EXPLAIN evidence
- [ ] Cache recommendations include invalidation + failure mode
- [ ] Estimates labeled as estimates

---

END OF DOCUMENT
