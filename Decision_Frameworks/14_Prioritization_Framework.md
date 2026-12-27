# PRIORITIZATION FRAMEWORK

Version: 1.0
Status: Official
Phase: 5 — Decision Frameworks
Authority: Mandatory

---

# Purpose

Decide what to work on next with consistent, defensible logic — so "priority" means the same thing on Monday as it did on Friday, and saying no gets easier.

---

# 1. The Priority Stack (In Order)

When deciding between items, resolve in this order — lower items never override higher ones without explicit escalation:

1. **Safety, security, compliance** — legal or data-loss items are not optional work; they preempt the roadmap.
2. **Broken promises** — commitments already made to customers/stakeholders with dates.
3. **Keeping the system alive** — reliability work that prevents imminent outages (capacity walls, critical debt).
4. **Highest-value roadmap items** — scored below.
5. **Everything else** — debt, polish, nice-to-haves — compete among themselves.

Items in a higher tier preempt lower tiers by default. Cross-tier exceptions require the Product Owner to state what promise or risk is being traded.

---

# 2. Scoring (RICE — Applied Honestly)

```
RICE = (Reach × Impact × Confidence) ÷ Effort
```

- **Reach** — how many users/transactions affected per quarter (use data; estimates labeled as such).
- **Impact** —3 Massive (moves the core metric) ·2 High ·1 Medium ·0.5 Low ·0.2 Minimal (use the scale consistently; don't inflate).
- **Confidence** —100% measured ·80% strong evidence ·50% informed guess. Below50% → either research first or mark as experiment.
- **Effort** — person-weeks INCLUDING review, tests, rollout, and documentation (not just coding).

Output: ranked table with each component visible — a single score hides bad assumptions.

---

# 3. Effort Honesty Rules

- Add20–50% contingency for unknowns (the "unknown unknowns" tax).
- Include integration, migration, and support costs — not just the happy-path build.
- Split anything larger than2–3 person-weeks into smaller items with their own scores — big items rank artificially well when effort is fuzzy.
- Research spikes: score them as effort with output = "knowledge to make the real decision," and DON'T score the dependent feature until the spike completes.

---

# 4. Impact Calibration (Keep It Stable)

Impact answers: how much does this move the metric the product actually cares about?

- Re-anchor quarterly: show the team last quarter's items with their impact scores vs outcomes; recalibrate drift.
- Guardrail check: an item that moves one metric but damages a guardrail (retention, performance, trust) gets its impact reduced or blocked in review.
- Infrastructure items: express impact as risk reduction or future speed (e.g., "enables2 features/quarter") — vague "good for the codebase" gets scored as Minimal until quantified.

---

# 5. Dependencies & Sequencing

- Hard dependency: B cannot start until A ships → A's value includes enabling B; note it in scoring, don't double-count.
- Quick wins: high RICE + low effort naturally surface — take them, but never let a stream of quick wins replace one high-effort/high-impact strategic item (portfolio balance: see Section6).
- Aging: any item scoring well for2+ quarters with no movement is blocked by something real — surface the blocker or kill the item.

---

# 6. Portfolio Balance

Pure score-ranking produces a lopsided portfolio. Reserve capacity explicitly (defaults, adjust per team):

- ~60% — top-scoring roadmap items
- ~20% — reliability, debt, and platform work (scored with the risk/speed framing)
- ~10% — experiments (low-confidence items that need evidence)
- ~10% — slack for interrupts and opportunities

Capacity reservation is a Product Owner decision, reviewed monthly.

---

# 7. The Say-No Protocol

When declining an item (or deferring):

1. State what it lost to (the item that took the slot) — comparison, not dismissal.
2. State the condition that would change the answer (a metric, a customer commitment, a threshold).
3. Log it in the backlog with the score components so it can be rescored with new information.
4. If the requester disagrees with scoring → challenge the COMPONENT (usually reach or effort), not the rank; update with evidence.

Deferral with a stated re-entry condition is a decision. Silence or "later" without conditions is avoidance.

---

# 8. Procedure (Per Cycle)

1. Collect candidates (roadmap, bugs, debt, requests, compliance).
2. Sort into priority tiers (Section1) — compliance and promises first.
3. Score tier4+ items with RICE (visible components).
4. Apply portfolio capacity (Section6).
5. Product Owner commits the cycle list; anything cut gets Say-No treatment.
6. Record: committed list, scores, capacity split — next cycle reviews outcomes vs predictions (calibration loop).

---

# 9. ADR / Record

Not every prioritization needs an ADR — the cycle record suffices. Use an ADR when:

- A cross-tier trade-off was made (shipping with known compliance gap for date X).
- The capacity split itself changes.
- A high-score item was overridden by a low-score one (stakeholder override — record who and why).

---

# 10. Verification

- Score components visible; no naked totals.
- Two people scoring the same item independently land within one RICE band (inter-rater check twice a year).
- Cut items have re-entry conditions recorded.
- Actual cycle outcomes reviewed against scores — reach/impact estimates improve over cycles.
- Team can name the current top3 priorities without checking a document.

---

END OF DOCUMENT
