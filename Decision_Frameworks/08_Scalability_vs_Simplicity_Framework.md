# SCALABILITY VS SIMPLICITY FRAMEWORK

Version: 1.0
Status: Official
Phase: 5 — Decision Frameworks
Authority: Mandatory

---

# Purpose

Decide when to invest in scalability mechanisms and when to deliberately choose the simple thing — defeating both premature optimization and the fantasy that scale problems arrive with warning.

---

# 1. The Two Failure Modes

**Failure A — Premature complexity:** queues, shards, caches, and services added for a scale that never comes (or arrives years later with different needs). Cost: every feature now pays interest on infrastructure nobody needs.

**Failure B — Scale surprise:** the simple design hits a wall during the growth moment (launch, viral event, enterprise deal) and the team frantically scales a foundation that wasn't ready. Cost: incidents, lost trust, emergency architecture.

The framework picks between them with numbers instead of anxiety.

---

# 2. Required Inputs

1. **Current load** — requests/day, data volume, concurrent users (measured, not guessed).
2. **Growth projection** — realistic next12 months: organic rate + known events (launch, campaign, enterprise onboarding).
3. **Capacity ceiling of current design** — measure or estimate where it breaks (DB connections, single-node memory, response time curve).
4. **Breakage cost** — what happens when the wall is hit: outage? degraded? data loss? Which is unacceptable?
5. **Time-to-scale options** — how long does the honest fix take when needed (vertical scale? read replica? cache?) — many walls have cheap ladders.

---

# 3. The Math (Do It Explicitly)

```
headroom = ceiling ÷ projected_peak_load

If headroom ≥3× with ≥6 months of margin → simple is fine; invest in monitoring, not infrastructure.
If headroom is1.5–3× → plan the ladder now, climb later (design WITH the seam, don't build the whole thing).
If headroom <1.5× or a known event exceeds the ceiling → build the scale mechanism BEFORE the event.
```

A ceiling you cannot articulate at all → measure first; an unmeasured system is managed by hope.

---

# 4. Decision Matrix

| Situation | Choice |
|---|---|
| Headroom ≥3×, growth modest | Simple. Add capacity alerts at70%. |
| Headroom ≥3×, known viral/enterprise event soon | Simple + pre-event load test + vertical scale plan |
| Headroom1.5–3× | Simple with SEAMS: interfaces that allow adding cache/replicas/queues without redesign |
| Headroom <1.5× at projected12-month peak | Invest now in the specific bottleneck (measure which) |
| Already hitting incidents from load | Stop features; fix foundation first |
| No data on any of the above | Instrument first — one week of measurement beats a week of architecture debate |

---

# 5. Seams (The Middle Path)

"Build the seam, not the mechanism":

- Cache: structure code so a cache layer can be added (read path isolated), without running Redis today.
- Queue: events at module boundaries so background processing can be extracted later.
- Sharding: keys designed with tenant/entity locality so a future split has a natural line.
- Replicas: read paths don't assume the writer for every query.

Seams cost little now; retrofitting them later costs a rewrite. Building the full mechanism now costs ongoing complexity.

---

# 6. Premature Optimization Red Flags (Reject These Early)

- Caching a query that runs200×/day on an indexed table.
- Microservices to "scale teams" of four engineers.
- Message queues between two modules in one process with no latency requirement.
- Database sharding before a single vertical scale step has been tried.
- Custom frameworks for problems solved by the platform.

Rule: optimize only with a measurement that names the bottleneck. "It might be slow" → benchmark it; benchmarks take hours, wrong architecture takes months.

---

# 7. Scale-Surprise Red Flags (Invest Now)

- Single database with no connection pooling strategy at projected load.
- Synchronous calls to >1 external service in a hot path.
- No rate limiting on cost-amplifying endpoints (AI inference, reports).
- File processing on the request thread.
- One region serving global users with no latency plan for enterprise SLAs.

---

# 8. ADR Contents

- Current load + projection + ceiling (with evidence)
- Headroom calculation
- Breakage cost statement
- Chosen path: simple / simple+seams / invest now
- Ladder: the exact steps to take IF load approaches the ceiling (so the response is pre-decided)
- Alerts that will trigger the ladder

---

# 9. Verification

- Capacity alerts fire in testing (chaos the threshold once) — not discovered in production.
- The ladder plan (Section8) is executable by someone other than the author.
- Simplicity choice holds: no incident traced to deferred scale work within the headroom assumption.
- Investment choice pays: measured bottleneck improves; no "we scaled before we had users" regret.

---

END OF DOCUMENT
