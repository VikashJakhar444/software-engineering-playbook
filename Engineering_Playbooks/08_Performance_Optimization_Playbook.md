# PERFORMANCE OPTIMIZATION PLAYBOOK

Version: 1.0
Status: Official
Phase: 4 — Engineering Playbooks
Authority: Mandatory

---

# 1. Trigger

A performance budget is breached, a customer complaint includes measured numbers, or a proactive profiling window is scheduled. "Feels slow" without a measurement does not start this playbook; it starts a measurement task (Section 4).

---

# 2. Roles

- **Investigator** — runs profiling and analysis.
- **Owner** — owns the affected service and accepts the optimization change.
- **Verifier** — independent confirmation that the before/after numbers are real (may be the Owner for small changes, never the Investigator alone for high-impact changes).

---

# 3. Budgets

Budgets are fixed numbers agreed per service and recorded in the service README. Default starting points:

| Signal | Budget (production) | Measurement window |
|---|---|---|
| Availability | 99.9% monthly | Rolling 30 days |
| Latency p95, read endpoints | < 400 ms | 5-minute buckets |
| Latency p95, write endpoints | < 800 ms | 5-minute buckets |
| Error rate | < 0.5% of requests | 5-minute buckets |
| Saturation (CPU) | < 70% average, < 90% p99 of pods | 1-minute buckets |
| Saturation (memory) | < 80% working set | 1-minute buckets |
| Web app: LCP | < 2.5 s on mid-tier mobile | 75th percentile field data |
| Web app: total JS shipped | < 200 KB gzip for first load | Per build |

A breach of any budget for 3 consecutive buckets opens an investigation ticket. A breach lasting 15 minutes escalates per the service's alert policy (Playbook 17).

---

# 4. Measure First — The Rule

**No optimization code is written before a baseline measurement exists.**

Baseline requirements:
1. The exact metric and percentile being targeted.
2. The environment and load conditions of the measurement.
3. The number (mean, p50, p95, p99 as appropriate) with sample count.
4. The recording of the measurement (screenshot, saved profile, query result).

Without a baseline, an "optimization" is an anecdote. If the change later regresses, you cannot prove it fixed anything.

---

# 5. Profiling Workflow

1. **Reproduce under representative load.** Production data where possible; otherwise production-shaped data volume. Synthetic benchmarks must state the request mix.
2. **Choose the layer before the tool:**

| Symptom | First tool |
|---|---|
| High CPU, request latency | CPU profile (flame graph) |
| Latency grows with memory, GC pauses | Heap profile + allocation profile + GC logs |
| Latency grows with concurrency, lock waits | Mutex/block profile, thread dump |
| Network or downstream wait | Distributed trace; compare server time vs client-observed time |
| Frontend jank, slow load | Browser performance panel; coverage tool; network waterfall |
| Slow database | Query plan (`EXPLAIN`), slow-query log, index usage |
| Disk-bound | IO stats, page-cache hit rate, fsync patterns |

3. **Profile at the right moment.** Capture during the slow period, not after recovery. Capture at least 60 seconds of representative traffic (or 1,000 requests, whichever is more).
4. **Identify the top contributors.** Optimize only the top 1–3 items that together account for a stated share (typically ≥ 80%) of the excess. Micro-optimizing item #17 on the flame graph is a waste.
5. **State the hypothesis in one sentence:** "Reducing N+1 queries in `OrderList` should cut p95 from 1,200 ms to under 500 ms because DB time is 700 ms of the 1,200 ms."
6. **Make one change.** One hypothesis per change. Multiple optimizations in one PR cannot be attributed.

---

# 6. Common Bottlenecks and Fixes

## 6.1 Rendering (Frontend)

| Bottleneck | Detection | Typical fix |
|---|---|---|
| Excessive re-renders | React Profiler / Vue perf trace showing repeated renders of the same subtree | Memoization, state colocation, key stability |
| Large JS bundle | Coverage tool, bundle analyzer | Code-split routes, drop unused deps, dynamic import |
| Layout thrash | Layout-shift entries, forced reflow in profiles | Batch reads/writes, `content-visibility`, avoid animating layout properties |
| Unoptimized images | Network waterfall showing multi-MB images | Responsive formats (WebP/AVIF), size variants, lazy loading below fold |
| Waterfall of serial requests | Network panel, request count | Prefetch, parallelize, inline critical path data |

## 6.2 Network

- Too many round trips: batch, cache, use HTTP/2 multiplexing, move to a single aggregated endpoint where chatty.
- Payload size: gzip/brotli, field selection in API responses, pagination (Playbook 13).
- Missing cache headers: add `Cache-Control` with explicit max-age; verify with a second-request waterfall.
- Cold connections: warm pools, connection reuse, preconnect hints for critical origins.

## 6.3 CPU (Backend)

- N+1 queries or calls: batch, join, or dataloader pattern.
- O(n²) or worse in hot paths: profile-guided fix; add a complexity note to the code.
- Repeated parsing/serialization of the same value: cache at the right scope (request > process), invalidate correctly.
- Unbounded work per request: enforce limits (page size, graph depth, fan-out caps).

## 6.4 Memory

- Unbounded caches: LRU with size limit and a stated hit-rate target.
- Retained references after request scope (leaks): heap diff before/after load test.
- Large object graphs copied repeatedly: stream, paginate, or use structured clones carefully.
- GC churn from short-lived allocations in hot loops: preallocate, reuse buffers, object pools only with evidence.

## 6.5 Database

- Missing index: check `EXPLAIN` for sequential scans on filtered/sorted columns; add index with a measured before/after.
- Over-fetch: select only needed columns; avoid `SELECT *` on wide tables.
- Lock contention: shorten transactions, move work out of transactions, revisit isolation level only with a written rationale.
- Connection pool exhaustion: size pool from measured concurrency; queue wait visible in traces.

## 6.6 Storage/IO

- Small writes amplified by fsync: batch writes, group commit, or async where durability allows (state the durability tradeoff explicitly).
- Cold reads: caching layer with an explicit invalidation strategy, not "cache and hope."

---

# 7. Before/After Evidence Requirement

Every optimization PR includes a `Performance Evidence` section:

```
Metric: <name, percentile>
Baseline: <number> (<conditions>, <date>, <sample size>)
After: <number> (<same conditions>, <sample size>)
Change: <-X% or +X ms improvement>
Method: <tool, command, or query used>
Side effects checked: <error rate, memory, correctness tests>
```

**Acceptance:** the change meets the stated goal, does not regress any other budget by more than 10%, and passes the full test suite. If the evidence section is missing or the numbers do not support the hypothesis, the PR is rejected — the author either reverts or re-measures.

For changes too small to measure in production (micro-optimizations inside a hot loop), a microbenchmark with a stated iteration count and environment is acceptable, plus a note on why production measurement is impractical.

---

# 8. Preventing Regression

1. Budgets from Section 3 become CI checks where automatable: bundle size, build time, benchmark suite thresholds on PRs touching hot paths.
2. Performance tests run nightly for the top 5 critical paths; failures open a ticket automatically.
3. Every optimization adds a comment or doc note pointing to the evidence so future readers know the number was real, not folklore.

---

# 9. Escalation

| Condition | Escalate to | Time |
|---|---|---|
| Budget breach unresolved after 2 business days of investigation | Engineering Lead with findings so far | Day 2 |
| Optimization requires a breaking API or data model change | Architecture decision (Phase 5) before implementation | Before implementation |
| Change regresses another budget during rollout | Abort rollout (Playbook 07); investigate | Immediate |
| Hotfix needed for a production performance incident | Incident path (Playbook 03) | Immediate |

---

# 10. Verification

- Evidence section present with baseline and after numbers under stated conditions.
- Budgets re-checked after deploy for 24 hours; no regression > 10% on any tracked signal.
- CI performance checks added where promised in the PR.

---
END OF DOCUMENT
