# REWRITE VS REFACTOR FRAMEWORK

Version: 1.0
Status: Official
Phase: 5 — Decision Frameworks
Authority: Mandatory

---

# Purpose

Decide between improving a system in place (refactor) and rebuilding it (rewrite) — with honesty about the second-system effect and the myth that rewrites start clean.

---

# 1. The Base Rate

Rewrites fail or overrun more often than refactors. The industry pattern is consistent: a rewrite starts with enthusiasm, discovers hidden behaviors encoded in the old system, and ships late — carrying the same underlying design mistakes unless the organization learned them.

Refactor-in-place ships value continuously and keeps the option to abort.

**Default: refactor.** The burden of proof is on the rewrite.

---

# 2. When Refactor Is the Answer (Most Cases)

- The system works but is slow to change (lead time is the pain).
- Specific hotspots are ugly, but the architecture is fundamentally sound.
- The team knows what "better" looks like incrementally.
- Business needs continuity — no freeze window available.
- The old system's behaviors are still needed (they usually are — they're customers).

---

# 3. When Rewrite Is Considered

All of the following should be true, not just one:

- The foundation is wrong for the direction: wrong language/runtime constraints, wrong data model at core, or architecture that cannot meet a hard requirement (compliance, scale) without full replacement.
- Incremental replacement is impossible: the coupling is so entangled that every change risks collapse (measure: change failure rate, incident rate per change).
- Business can tolerate a parallel period (features slow while both run).
- The team has learned WHY the old one failed — and the rewrite plan explicitly prevents each cause.
- Leadership accepts the estimate with contingency (real rewrites take2–3× optimistic estimates).

---

# 4. Evaluation Criteria

| Criterion | Weight | Refactor evidence | Rewrite evidence |
|---|---|---|---|
| Change failure rate / incident rate per deploy |20 | Low → refactor | High despite fixes → rewrite |
| Measured performance/architecture ceiling hit |20 | Headroom remains → refactor | Hard wall hit → rewrite |
| Hidden behavior inventory (undocumented business rules) |15 | Well-documented → rewrite safer | Unknown → refactor |
| Available freeze/parallel-run capacity |15 | None → refactor | Possible → rewrite viable |
| Team's causal understanding of past failures |15 | Shallow → rewrite will repeat | Deep → rewrite has a chance |
| Continuous value delivery requirement |15 | Strict → refactor | Flexible → rewrite viable |

---

# 5. Strangler Pattern (Preferred Middle Path)

If replacement is needed, do NOT big-bang:

1. Identify the seam: an interface where old and new can coexist (facade, API gateway, event boundary).
2. Build the new system behind the seam, feature by feature.
3. Route traffic incrementally (1% →10% → full) with rollback at each step.
4. Redirect old functionality to new as it completes; kill old paths when traffic reaches zero.
5. Decommission old system ONLY after a full billing/behavior parity audit.

The strangler converts "rewrite" into a sequence of reversible refactors — and gives real usage data before commitment.

---

# 6. Hidden Behavior Inventory (Mandatory Before Either Path)

Before deciding, build the inventory:

- Every business rule in code (including weird conditionals — they're usually incidents past).
- Every external integration contract (including undocumented quirks partners rely on).
- Every report/metric stakeholders extract (they'll notice if numbers shift).
- Data quirks: nulls that mean something, status codes with history.

Method: code archaeology + stakeholder interviews + production log sampling. If this inventory is incomplete, a rewrite WILL surprise you — that's the classic failure.

---

# 7. Decision Rules

- Pain is "code is ugly" → refactor. Pain is "cannot meet a hard requirement" → evaluate rewrite seriously.
- Rewrite proposal without the Section6 inventory → reject and send back.
- Rewrite proposal without a strangler/migration plan → reject (big-bang is the failure mode).
- Refactor stalls twice for the same structural reason → reopen with fresh evidence.
- Never rewrite AND change business behavior simultaneously — keep behavior constant to isolate the migration risk, then evolve.

---

# 8. ADR Contents

- Pain quantified (metrics: lead time, incidents, perf ceiling)
- Hidden-behavior inventory status
- Criterion scores with evidence
- If rewrite: strangler plan with stages, rollback points, parity checklist
- What we learned from the old system's failure (explicit list)
- Review cadence: stage gates after each strangler step

---

# 9. Verification

- Refactor path: measurable improvement in lead time/failure rate within two quarters; behavior unchanged (regression suite green).
- Rewrite path: each stage ships with rollback tested; parity audit passes; old system decommission date holds.
- Either way: the underlying failure causes from the old system do not reappear — that's the actual success test.

---

END OF DOCUMENT
