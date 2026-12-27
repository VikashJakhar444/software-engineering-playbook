# SCALING PATTERNS

Version: 1.0
Status: Official
Phase: 9 — Patterns Library
Authority: Mandatory

---

# Purpose

Patterns for growing capacity — vertical vs horizontal, sharding, replicas, load shedding, backpressure, queue leveling — chosen by bottleneck, not fashion.

---

# 1. Find the Bottleneck First (Law of Constraints)

A system scales at its slowest component. Before adding infrastructure:

1. Measure: where does queueing start? (CPU saturating? DB connections exhausted? Disk I/O? Lock contention? Single-threaded process?)
2. Apply the constraint discipline: optimize/remove the bottleneck ONLY; gains elsewhere are mirages.
3. Re-measure — the bottleneck moves; repeat.

Scaling without measurement produces expensive systems that are still slow at the same point.

---

# 2. Vertical vs Horizontal

**Vertical (bigger machine):**

- Fast, simple, keeps consistency easy — first lever for most single-node bottlenecks.
- Ceiling exists (physical/VM max); downtime for resize (usually); cost grows superlinearly at top tiers.
- Do this BEFORE micro-distributing a workload — teams skip the easy step.

**Horizontal (more machines):**

- Near-unlimited, failure-tolerant with replication — but requires: statelessness, distribution logic, consistency handling, more operational surface.
- Rule: make the app stateless first (externalize session/cache/files) — horizontal scaling of stateful apps without a plan = data corruption.

**Sequence:** vertical headroom → cache/index/query fixes → read replicas → horizontal stateless tier → shard state (Section4).

---

# 3. Read Replicas

- Offload read-heavy workloads: reporting, list pages, analytics reads → replicas.
- **Replica lag:** reads after writes may be stale — read-your-writes routing: post-write reads hit primary (or session-sticky), or accept UX-visible lag.
- Split-lag policy: which reads tolerate staleness (search/browse: yes; account balance: no).
- Connection routing: separate pools for primary vs replica reads — misrouting writes to replicas = silent data loss.
- Lag monitoring + alert (lag > threshold = degrade reads to primary or shed).

---

# 4. Sharding (Partitioning)

When one node's data/CPU is exhausted after everything else:

- **Shard key choice is the decision that lasts:** natural entity (tenant_id, user_id, region) with even distribution and query locality — bad keys hot-spot (all activity on one shard) or scatter-gather everything.
- Queries carrying the shard key route directly; queries without it fan out (expensive — minimize or maintain global index).
- Resharding is painful: choose a key that supports growth (hash-based distribution over time ranges for time-series; tenant-based for multi-tenant SaaS).
- Hot-shard problem: one tenant too big → sub-partition or dedicated-node override for giants.
- Introduce sharding with a migration plan and dual-read validation before cutover.

---

# 5. Load Shedding

When overloaded, protect the core: **reject new work rather than degrade everything.**

- Priority tiers: health checks + critical writes accepted; heavy/best-effort rejected early (503 + Retry-After).
- Shed at the EDGE (load balancer/gateway) before burning app/DB resources.
- Bulkhead per tenant/class so one flood doesn't starve all (see Resilience patterns).
- Users prefer fast honest failure over slow universal failure — timeouts worse than immediate503.

---

# 6. Backpressure

Downstream overwhelmed → upstream must SLOW DOWN, not buffer infinitely.

- Pull-based consumers naturally pace (consumer fetches when ready).
- Push systems: explicit credit/ack-based flow control, or429 upstream.
- Unbounded queues are debt: depth = hidden backlog = eventual either-full-disk or massive staleness. Set max depth → shed or spillover.
- Monitor queue depth growth rate — early backpressure signal before user impact.

---

# 7. Queue-Based Leveling (Smooth the Spikes)

Bursty expensive work (reports, emails, media processing) → enqueue + worker pool at sustainable rate.

- Absorbs spikes; workers sized to steady-state, not peak.
- User feedback: immediate acceptance + async completion (see Sync vs Async hybrid).
- Backlog SLA: alert on age of oldest job (not just count) — freshness guarantees.
- Priority lanes only when truly needed (Section5 of Messaging patterns — avoid starvation).

---

# 8. Scaling Decision Table

| Symptom | First move |
|---|---|
| CPU-bound single node | Vertical scale, then profile/optimize, then horizontal stateless |
| Read load overwhelming DB | Cache (with invalidation plan) → read replicas → replicas+split-lag policy |
| Write throughput ceiling | Optimize writes (batch, indexes, connection pool) → partition/shard |
| Disk I/O | Faster storage, archive cold data, reduce write amplification |
| Memory pressure (cache) | Right-size cache, TTLs, eviction policy review — not just more RAM |
| Queue backlogs | More consumers (if downstream ok) → shed low-priority → backpressure upstream |
| External API ceiling | Cache, batch, vendor rate increase, degrade gracefully |

---

# 9. Anti-Patterns

- Premature sharding at10k rows.
- Microservices to "scale" that don't address the actual bottleneck (usually one DB).
- Auto-scaling to hide a memory leak (scaling up forever = paying for garbage).
- Load balancing without health checks (distributing to dead/sick nodes).
- No chaos/failure testing of the scale plan — scaling changes failure modes.
- Ignoring cost: scale-out economics vs scale-up — measure $ per1k requests at each tier.

---

# 10. Verification

- Load test at10× current peak: identify the NEXT bottleneck before it arrives (documented).
- Failover drill: kill primary/replica → behavior matches design (RTO measured).
- Shard-key validation: distribution evenness checked on real data (max/min shard load ratio <2×).
- Shedding test: overload injection → critical paths stay within SLO, non-critical rejected cleanly.
- Cost per unit tracked through each scaling step — efficiency not forgotten.

---

END OF DOCUMENT
