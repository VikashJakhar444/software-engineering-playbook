# BUILD VS BUY FRAMEWORK

Version: 1.0
Status: Official
Phase: 5 — Decision Frameworks
Authority: Mandatory

---

# Purpose

Decide whether to build a capability internally or buy it — using total cost and strategic fit, not developer enthusiasm or sticker price.

---

# 1. Decision Statement Template

"We must obtain [capability] to achieve [outcome] under [constraint]. Options: build in-house, buy SaaS, adopt open source, or hybrid."

---

# 2. Classification First

Ask in order:

1. **Is it core to our differentiation?** If customers choose us BECAUSE of this capability → lean build. If it's table stakes everyone has → lean buy.
2. **Is it commodity infrastructure?** Auth, email, payments, monitoring for most teams → buy unless compliance says otherwise.
3. **Is it regulated/sensitive?** Health data, government → check what buying means for compliance posture first.

Classification sets the prior. Scoring then tests it.

---

# 3. Scoring Matrix

Score each option1–5 per criterion. Weights are defaults — adjust BEFORE scoring.

| Criterion | Weight | Build | Buy | Notes |
|---|---|---|---|---|
| Strategic fit (differentiation) |25 | | | Core → high build score |
| Time to value |15 | | | Can we ship this quarter? |
| Total cost3 years (build: eng time + ops; buy: license + integration + vendor mgmt) |20 | | | Use realistic eng-month rates |
| Control & customization depth |15 | | | Must-have gaps vs vendor roadmap |
| Compliance & data control |10 | | | Data residency, audit, DPAs |
| Vendor risk (lock-in, pricing power, existence) |10 | | | Exit cost matters |
| Team capability & opportunity cost |5 | | | What we DON'T build if we build this |

Evidence rule: every score has a one-line basis. "Feels cheaper" is not evidence.

---

# 4. Hidden Cost Checklist (Build)

- Maintenance forever (year2+ often exceeds initial build)
- On-call surface and runbooks
- Security obligations (you now own the CVEs)
- Documentation, training, support for internal users
- Integration with your own identity, logging, billing
- The engineer who built it leaves — knowledge transfer cost

Hidden costs of build are routinely underestimated by50–100%. Challenge optimistic estimates with "who maintains this at3 AM in year two?"

---

# 5. Hidden Cost Checklist (Buy)

- Integration work (SSO, data sync, provisioning)
- Vendor management overhead (reviews, audits, QBRs)
- Pricing growth: today's $X becomes $X×N at scale — model usage tiers
- Feature gaps → spreadsheets and manual processes (shadow ops)
- Exit: data export, contract termination, migration time (estimate in weeks)
- Compliance review of the vendor (questionnaires, SOC2, DPA)

---

# 6. Decision Rules

- Weighted scores within10 points → default to BUY for non-differentiating capabilities (build only if strategic fit criterion was the differentiator).
- If build wins ONLY on control/customization → consider hybrid: buy the core, build the delta as an extension/integration layer.
- If buy wins ONLY on time → check whether speed matters at this stage; a prototype you'll discard may favor buy.
- Never build what a reputable vendor does at commodity pricing UNLESS data control or differentiation demands it.

---

# 7. Hybrid Patterns

- **Buy + extension layer** — vendor core, your integration/branding glue.
- **Open source + managed hosting** — control of code, ops of someone else.
- **Build thin, buy deep** — you own the UX/data model, vendor owns the hard engine (e.g., payments processor).

State which layer you own explicitly — hybrid failure usually comes from owning both layers accidentally.

---

# 8. Reversal Path

Before committing:

- Build path: define the "we should have bought" review date (typically at first major maintenance pain or scale milestone).
- Buy path: define exit criteria in the contract evaluation (data portability, API stability, price caps).

---

# 9. Decision Record Requirements

ADR must state: weights used, scores with evidence, hidden-cost estimates for BOTH options, chosen hybrid layer if any, and the review date.

---

# 10. Verification

The decision was good when, one year later:

- Total cost matched the estimate within reasonable range (±30%).
- The team is not regretting the control/velocity trade-off.
- An exit path exists on paper and was never needed (or was executed cleanly).

---

END OF DOCUMENT
