# DATABASE SELECTION FRAMEWORK

Version: 1.0
Status: Official
Phase: 5 — Decision Frameworks
Authority: Mandatory

---

# Purpose

Choose a data store from workload reality — access patterns, consistency, scale, operations — not from the last article read.

---

# 1. Decision Statement

"We need to persist [data shape] serving [workload] at [scale] with [consistency/latency requirements], operated by a team of [size] with [ops maturity]."

---

# 2. Workload Questions (Answer Before Comparing Products)

1. **Primary access patterns** — list the top5 queries: point lookup? range scan? graph traversal? full-text? time-series aggregation? write-heavy ingest?
2. **Data shape** — highly relational with integrity? document-ish with varying schema? key-value? edges/relationships first?
3. **Consistency** — financial/inventory (strong) vs feeds/analytics (eventual acceptable)?
4. **Latency budget** — p95 per query class (ms).
5. **Volume** — rows now, at12 months, growth rate; write QPS vs read QPS.
6. **Transaction needs** — multi-row/multi-entity ACID? single-row idempotency enough?
7. **Team ops capacity** — who runs backups, upgrades, tuning? Honest answer only.

---

# 3. Model Screening

| If your answers show... | Consider first | Avoid initially |
|---|---|---|
| Rich relations, integrity, ad-hoc queries | PostgreSQL | NoSQL "for scale" |
| Flexible schemas, document aggregation, simple access | Document store (MongoDB etc.) | Rigid RDBMS migrations-heavy design |
| Extreme scale key lookup, session/cache | Redis / key-value | RDBMS as cache |
| Time-series metrics/events | TimescaleDB / InfluxDB-class | Generic SQL with manual partitioning |
| Graph traversals as core (social, recommendations) | Graph DB | SQL recursive CTEs at scale |
| Search (text, facets) | Elasticsearch/OpenSearch | LIKE queries |
| Analytical scans over large history | Columnar/warehouse (BigQuery-class, ClickHouse) | Row store for heavy aggregation |
| Massive ingest + simple access | Wide-column (Cassandra-class) — only with team skills | Without ops expertise |

Rule: the default for most product teams with relational data is PostgreSQL until a measured limit says otherwise. "We might need scale later" is not a reason — migration paths exist (Section6).

---

# 4. Comparison Criteria (Weighted)

| Criterion | Weight |
|---|---|
| Access-pattern fit (top5 queries natural) |30 |
| Consistency/transaction correctness |20 |
| Operational burden vs team capacity |15 |
| Scale headroom with measured evidence |15 |
| Ecosystem (tooling, drivers, backups, GUI) |10 |
| Cost at projected volume |10 |

Score with evidence from the PoC benchmark — never from documentation claims alone.

---

# 5. Proof of Benchmark

Before committing:

- Load the top5 queries against a dataset at10% projected volume.
- Measure p50/p95, and write throughput under concurrent load.
- Test failure behavior: primary down, replica lag, connection pool exhaustion.
- Test the boring path: backup restore into a scratch environment, timed.
- Record results in the ADR.

---

# 6. Migration & Multi-Store Realism

- Polyglot persistence (multiple stores) is a cost — every store is another backup, monitor, and on-call surface. Default to ONE store that covers most needs.
- If split is justified: name the boundary (e.g., PostgreSQL for transactional, warehouse for analytics, Redis for cache) and the sync mechanism.
- Plan the exit: logical dump/export tested in the PoC, not assumed.

---

# 7. Decision Rules

- Team has never operated a distributed database → single-node primary + replicas before any sharded cluster.
- Strong consistency required for money/inventory → SQL with transactions; event sourcing only with proven need.
- Full-text search is a product requirement → don't fake it with LIKE; budget the search store.
- Time-series is the dominant workload → purpose-built beats generic with manual partitioning (until proven otherwise).
- If scores tie → choose the one the team already knows. Familiarity beats marginal technical advantage at startup scale.

---

# 8. ADR Contents

- Workload answers (Section2) verbatim
- Models considered and screened out (with reasons)
- Weighted scores + benchmark evidence
- Chosen store + topology (HA, backups, retention)
- Rejected alternatives and their trigger conditions for reconsideration
- Exit path

---

# 9. Post-Decision Guardrails

- Schema/migration discipline defined on day one (expand-contract, review gate).
- Backup verified by RESTORE TEST before first production write — a backup that's never restored is a hypothesis.
- Slow-query review weekly first month, then monthly.
- Capacity alert at70% of any measured limit.

---

# 10. Verification

Selection succeeded when:

- Top5 production queries hit p95 targets at current volume with headroom.
- Restore test passed with documented RPO/RTO.
- Team can explain failure modes (what happens when primary dies) in their own words.
- Cost at scale projection is within budget with a review threshold set.

---

END OF DOCUMENT
