# SEARCH PATTERNS

Version: 1.0
Status: Official
Phase: 9 — Patterns Library
Authority: Mandatory

---

# Purpose

Patterns for building search: indexing pipelines, fuzzy matching, faceting, reindexing, and query-vs-index optimization — so search relevance and latency are engineered, not hoped for.

---

# 1. Architecture: Two Systems

Search is almost never one system: it's a **write path** (documents → index) and a **read path** (query → ranked results) with different SLAs.

```
Write: source of truth → transform/enrich → index (async, near-real-time)
Read:  query → parse/rewrite → index lookup → rank → hydrate → present
```

The source of truth (database) owns correctness; the index owns retrieval. They WILL diverge temporarily — design for reconciliation (Section6).

---

# 2. Indexing Pipeline

**Transform:** source records → search documents (denormalize for retrieval; join-ahead-of-time is the point of an index).

- Map fields to searchable/keyword/numeric/date types explicitly.
- Normalize at index time: lowercase, accent-fold, tokenize per language — never at query time alone.
- Enrich: derived fields (popularity, recency boosts), permissions/tenant fields for filtering.

**Consume:** CDC (Debezium-class) or outbox events or scheduled sync — each has trade-offs:

- CDC: near-real-time, schema-coupled.
- Eventual via app events: decoupled, requires event coverage for ALL mutations (miss one path = stale forever).
- Batch: simplest; staleness = sync interval — acceptable for reference data, not for transactional search.

**Idempotency:** reindexing the same document twice must be safe (deterministic doc IDs).

---

# 3. Fuzzy & Typo-Tolerance

- Edit distance (Levenshtein) with max distance scaled by term length: distance1 for4–5 chars,2 for6+.
- Prefix/infix matching for as-you-type (suggesters) — bounded by performance (prefix length minimum2–3 chars).
- Synonyms at index time for stable vocab; query-time for rapidly changing slang.
- Phonetic matching (Soundex/metaphone-class) only for names/people search — noisy for general text.

**Relevance rule:** precision-first for transactional search ("find my order"), recall-first for exploratory ("knowledge base"). Tune separately; don't share one config blindly.

---

# 4. Faceting

- Facet counts = aggregation over matching set — expensive on unbounded sets: use filtered aggregations, precompute for stable dimensions.
- Facet values from the index (not live DB) — document the staleness.
- Multi-select facets: counts computed against OTHER facet filters (standard UX expectation) — get this wrong and users distrust results.
- Limit facet value cardinality; top-N + "other" bucket for high-cardinality fields (tags, authors).

---

# 5. Reindexing & Schema Changes

**Blue-green index pattern:**

1. Build new index (alias `products_v2`) with new mapping while old (`products_v1`) serves traffic.
2. Backfill from source of truth in batches with progress metrics.
3. Run relevance/latency comparison (shadow queries against both).
4. Flip the read alias atomically.
5. Keep old index for rollback window; delete after.

**Mapping changes:** some are additive (safe), some require reindex (type changes, analyzer changes) — never mutate mappings in place on a live index without the blue-green flow.

**Zero-downtime rule:** reads never point at an index under construction.

---

# 6. Consistency & Reconciliation

- Users expect "just wrote it → can find it": deliver via (a) fast CDC (<seconds), or (b) read-your-writes path (search immediately after write hits source until index catches up — show indexing state in UX).
- **Reconciliation job:** periodically compare source count/content vs index for sampled records; alert on drift beyond threshold.
- Deletions are the classic leak (delete in DB, ghost in index): ensure delete events propagate; tombstone hygiene.
- Permissions drift: permission fields stale in index = data leak. Invalidate/reindex on access change; short index-TTL for permission-bearing docs.

---

# 7. Query vs Index Optimization Order

When search is slow or bad, fix in this order:

1. **Query shape** — filters before full-text; bound result windows (deep pagination → cursor/search_after); avoid wildcard-leading patterns.
2. **Index design** — right field types, no unnecessary analyzed fields (they cost memory), doc-values for sorting/aggregations.
3. **Sharding/routing** — route by tenant/namespace when queries always filter by it (smaller candidate sets).
4. **Caching** — filter/facet caches for hot queries; NEVER cache personalized results without user scope.
5. **Scale** — only after1–4: more nodes, dedicated replicas for search vs ingest.

**Measurement:** every change gets query latency (p95), relevance metrics (Section8), and resource usage before/after.

---

# 8. Relevance Quality Loop

- **Golden set:**100–500 representative queries with judged results (ideal ranking) — the regression suite for relevance.
- **Metrics:** precision@k, recall@k, nDCG for ranked sets; click-through and zero-result rate in production.
- **Zero-result queries:** reviewed weekly — they're either missing content, broken synonyms, or user intent you don't serve yet.
- **A/B test** ranking changes with engagement metrics — never ship a ranking change on vibes.
- Tuning cadence: after content-type changes or monthly — relevance decays as content grows.

---

# 9. Anti-Patterns

- LIKE '%term%' scans posing as search (fine at10k rows; failure at1M).
- Search on write path (synchronous index inside the transaction) — couples latency, breaks availability.
- One giant index mixing tenants without filter discipline — noisy neighbors and leak risk.
- Deep offset pagination (`from:10000`) — use cursor pagination.
- Relevance tuned only by engineers — involve actual users' queries in the golden set.

---

# 10. Verification

- Index freshness SLO stated (e.g.,95% of docs searchable <5s after commit) and monitored.
- Reindex drill executed with blue-green within RTO.
- Golden-set relevance suite in CI for ranking changes.
- Load test: p95 query latency at peak QPS with realistic queries (not synthetic match-all).
- Reconciliation shows zero (or bounded, explained) drift for30 days.

---

END OF DOCUMENT
