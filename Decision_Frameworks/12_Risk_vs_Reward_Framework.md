# RISK VS REWARD FRAMEWORK

Version: 1.0
Status: Official
Phase: 5 — Decision Frameworks
Authority: Mandatory

---

# Purpose

Evaluate risk-bearing decisions with structured probability-impact analysis and explicit risk appetite — so risk is chosen deliberately, not discovered in production.

---

# 1. Core Model

```
Risk exposure = Probability × Impact
```

Score each1–5 (or use the qualitative table below). The output is not a number for its own sake — it's a conversation about whether the reward justifies the exposure and whether mitigation moves the math favorably.

---

# 2. Scoring Scales

**Probability:**1 Rare (<5% in12 months) ·2 Unlikely (5–25%) ·3 Possible (25–50%) ·4 Likely (50–80%) ·5 Almost certain (>80%)

**Impact (combined across users/data/money/reputation/time):**

| Score | User | Data | Money | Reputation |
|---|---|---|---|---|
|1 | None | None | <0.5% month revenue | Internal only |
|2 | Minor friction | Internal data at risk | <2% | Known to a few users |
|3 | Feature blocked | Limited customer data | Quarter's budget | Social mention, recoverable |
|4 | Major outage/loss | Significant breach scope | Company-level | Press coverage |
|5 | Safety/legal exposure | Catastrophic/existential | Existential | Long-term brand damage |

**Severity band:** Exposure1–4 Low ·5–9 Medium ·10–16 High ·17–25 Critical.

---

# 3. Risk Appetite (Set Per Organization, Reaffirmed Quarterly)

- **Critical (17–25):** Not accepted without mitigation to ≤9. Sponsor approval required to proceed with residual risk.
- **High (10–16):** Mitigate to ≤9 or explicit written acceptance by accountable owner.
- **Medium (5–9):** Accept with monitoring and a review date.
- **Low (1–4:** Accept; no ceremony.

Product launches: zero unresolved Critical risks. Security/privacy: same bar, plus Security Lead sign-off.

---

# 4. Mitigation Options (In Order of Preference)

1. **Avoid** — don't do the risky thing (remove the feature/change).
2. **Reduce** — lower probability (tests, canary, validation) or impact (backups, rate limits, blast-radius isolation).
3. **Transfer** — insurance, vendor SLA penalties, shifting the component to a party better positioned.
4. **Accept** — only within appetite, with monitoring and a stated trigger to revisit.

For each mitigation: new probability/impact score, cost of mitigation, and who owns it.

---

# 5. The Procedure

1. Frame the decision and the risk statement: "If [event], then [impact] because [cause]."
2. List risks: technical, product, security, compliance, operational, people (bus factor), schedule.
3. Score each (probability × impact) with evidence for the scores.
4. Apply appetite (Section3) — flag violations.
5. Choose mitigations; re-score residual risk.
6. Compare residual risk against the REWARD: what's the upside if we proceed? (Benefit magnitude, reversibility of the decision.)
7. Decide: proceed / proceed-with-conditions / don't proceed.
8. Record in ADR; schedule review for High+ risks.

---

# 6. Reward Side (Don't Skip It)

Risk without reward analysis is fear management. For each risk-bearing option:

- What is gained (concrete: revenue, learning, time-to-market, strategic position)?
- Is the reward reversible if the risk materializes?
- What's the cost of NOT acting (status quo risk is also a risk — often underweighted)?

A decision framework that only counts downside is a veto machine.

---

# 7. Pre-Mortem Technique

Before committing:

1. Assume it's [date +6 months] and this decision failed spectacularly.
2. Each participant writes: what went wrong (individually, silently — avoids groupthink).
3. Cluster the failures; score the top items with Section2.
4. Add mitigations for the plausible ones; revisit the decision.

Pre-mortems catch risks that planning meetings systematically miss because optimism dominates live discussion.

---

# 8. Decision Rules

- High-probability + high-impact with no viable mitigation → stop. The framework worked.
- Scores are guesses in low-data situations → buy information first (spike, prototype, one customer call) instead of deciding blind.
- The same risk keeps appearing across decisions (vendor X, legacy Y) → it's a program-level issue, not a per-decision one; escalate to a portfolio review.
- Reversibility changes the math: two-way doors tolerate higher residual risk; one-way doors demand lower.

---

# 9. ADR Contents

- Risk table with scores + evidence
- Appetite check (violations + approvals)
- Mitigations chosen with residual scores
- Reward statement (what we gain, cost of inaction)
- Pre-mortem top findings
- Owners and review dates for High+ residual risks

---

# 10. Verification

- Every launch checklist shows risk register status; zero Criticals open at ship.
- Post-hoc: for the top risks, did materialized incidents match their scores? (Calibrate scoring annually.)
- Risk owners actually review on schedule (sample quarterly).
- Decisions made faster than before — structure should accelerate, not stall.

---

END OF DOCUMENT
