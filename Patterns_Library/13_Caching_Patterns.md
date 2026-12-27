# CACHING PATTERNS

Version: 1.0
Status: Official
Phase: 9 — Patterns Library
Authority: Mandatory

---

# Purpose

Cache strategies — cache-aside, write-through, write-behind, invalidation, stampede protection, key design — chosen by consistency need, not habit.

---

# 1. The First Truth

**Cache invalidation is the hard part; storing bytes is trivial.** Every cache decision is really an invalidation decision: who updates it, when, and what users see if it's stale.

**The second truth:** a cache without monitoring is a future incident — hit rate, eviction, memory, and staleness are all first-class metrics.

---

# 2. Cache-Aside (Lazy Population) — The Default

```
Read:  app → cache? → hit: return | miss: read DB → write cache → return
Write: update DB → invalidate (delete) cache key
```

**Use when:** read-heavy, tolerating brief staleness, general-purpose.

**Failure modes to design for:**

- **Stale after write** — delete (not update) on write to avoid the classic delete-then-concurrent-repopulate race; consider delete+delayed-delete or versioned keys for high consistency needs.
- **Thundering herd** — N misses on the same key fire N DB queries: see Section5.
- **Inconsistent deletes** — a failed invalidation leaves stale data: invalidate after commit; handle failure with TTL bound as safety net.

---

# 3. Write-Through

```
Write: app → cache AND DB (both written synchronously, cache-first or dual-write)
Read:  always from cache
```

**Use when:** read-after-write consistency matters and dataset fits cache memory.

**Cost:** every write pays cache latency; cache is now on the write path — its failure blocks writes unless you add bypass logic.

---

# 4. Write-Behind (Write-Back)

```
Write: app → cache (acknowledge fast) → async batch flush to DB
```

**Use when:** write throughput must exceed DB capacity (e.g., high-frequency metrics, activity streams).

**Risks:** data loss window on cache failure (accept explicitly or use persistent cache/WAL); ordering must be preserved on flush; backpressure when DB falls behind.

**Never** use for money or data where loss is unacceptable without a durable buffer in front.

---

# 5. Stampede (Thundering Herd) Protection

When a hot key expires, every concurrent reader misses together.

Defenses (layer as needed):

1. **Single-flight / request coalescing** — only ONE in-flight load per key; others wait for it. (Best first line.)
2. **Lock with short lease** — one process loads, others get stale value or wait briefly.
3. **Stale-while-revalidate** — serve the expired value while one refresher updates it in background (users never wait; needs an old value to exist — combine with early-expire).
4. **Jittered TTLs** — randomize expiry so a whole cohort doesn't expire at the same second.
5. **Soft TTL + hard TTL** — soft expiry triggers background refresh; hard expiry forces blocking load.

**Alert:** miss-rate spike on a single key = stampede signature.

---

# 6. Key Design

```
{app}:{env}:{tenant_id}:{entity}:{id}[:{variant}
```

Rules:

- **Tenant/user scope is part of the key — always** (cross-tenant cache leaks are security incidents).
- Include variant dimensions that change the result (locale, plan, feature-flag version) or you'll serve the wrong variant.
- Version the namespace (`cache:v2:...`) — schema changes flip the namespace instead of invalidating individually.
- Keep keys deterministic and derived only from request context (no timestamps in keys unless part of the data semantics).
- Cap size; hash long dynamic parts; avoid unbounded key cardinality (user-controlled segments → memory blowup).

---

# 7. Invalidation Strategies

| Strategy | Mechanism | Best for | Weakness |
|---|---|---|---|
| TTL | Time-based expiry | Tolerable staleness | Stale window up to TTL; stampedes without jitter |
| Event-driven | Domain events delete keys | Strong consistency needs | Coverage gaps (missed event = stale forever) |
| Versioned keys | Bump version prefix | Bulk invalidation, deployments | Old versions need GC |
| Namespace flush | Delete whole prefix | Releases/schema changes | Blunt; cold-start cost |
| Write-through | Cache updated on write | Read-after-write | Cache on write path |

**Rule: TTL is the safety net for every event-driven invalidation** — events reduce staleness, TTL bounds the worst case.

---

# 8. What NOT to Cache

- Authorization/permission results (security-critical invalidation is unforgiving — or cache with very short TTL + explicit revoke hooks).
- Freshness-critical financial values without write-through.
- Unbounded per-user blobs without size policy (memory exhaustion).
- The result of an unbounded query (cache the page, not the infinite set).
- Anything you cannot invalidate on demand — list those keys first; if you can't name the invalidation path, don't cache it.

---

# 9. Multi-Layer Caches

Browser → CDN → application → database buffer are standard — each layer needs:

- Consistent key/versioning story across layers (or explicit layer-specific invalidation: CDN purge API on deploy).
- Freshness order: the closest layer to the user has the shortest TTL (usually).
- Understand blast radius: CDN caching a personalized page = leaking data between users (cache-control discipline: private vs public).

---

# 10. Verification

- Hit rate dashboards per key namespace; target stated (e.g., >90% for reference data).
- Staleness test: write → read from a second node → assert freshness expectation (or documented staleness window).
- Stampede test: expire hot key under load → DB QPS spike bounded by single-flight (measured).
- Invalidation drill: trigger event → all layers reflect it within the documented window.
- Memory/eviction monitoring: eviction rate rising = capacity problem, not a mystery.

---

END OF DOCUMENT
