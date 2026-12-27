# VENDOR SELECTION FRAMEWORK

Version: 1.0
Status: Official
Phase: 5 — Decision Frameworks
Authority: Mandatory

---

# Purpose

Select vendors and suppliers with structured evaluation, contractual protection, and exit planning — treating vendor selection as a long-term liability, not a purchase.

---

# 1. Scope

Applies to: SaaS tools, infrastructure providers, outsourced services, professional services, and any contract >[threshold] or touching customer data.

Does NOT apply to: commodity SaaS under [threshold] with monthly billing and easy exit (still apply the quick screen, Section2).

---

# 2. Quick Screen (Pass/Fail)

1. Data classification: will customer/PII data flow to them? → requires security review + DPA.
2. Business criticality: outage impact on us (none / degraded / down)?
3. Contract term: can we exit month-to-month initially? (Long commitments need stronger diligence.)
4. Compliance: required certifications present (SOC2 Type II, ISO27001, etc.) — verify, don't trust the marketing badge.
5. Financial viability: company age, funding/revenue signals; for critical vendors, a viability check is mandatory.

Fail a critical gate → next candidate, no exceptions for friends or favorites.

---

# 3. Evaluation Criteria

| Criterion | Weight | Evidence |
|---|---|---|
| Capability fit (our actual use case, proven in trial) |25 | Structured trial against our real scenarios |
| Security & compliance |20 | Report review, questionnaire, DPA terms |
| Total cost of ownership (subscription + integration + admin + growth tiers) |15 | Cost model at12-month projection |
| Reliability (SLA, status history, support quality during trial) |15 | SLA terms; incident history; support response test |
| Vendor viability & alignment |10 | References from comparable customers |
| Exit & portability |10 | Export format/test, data deletion terms, contract exit clauses |
| Integration effort |5 | Technical spike if non-trivial |

---

# 4. Evaluation Procedure

1. **Requirements list** — must-have vs nice-to-have, from actual users (not the loudest evaluator).
2. **Shortlist** — minimum2, maximum4 candidates; more degrades rigor.
3. **Structured trial** — same scenarios for every candidate, scored by the same people against the same rubric.
4. **Reference checks** — ask the vendor's reference about FAILURE: "when did it break, how was support?" References provided by the vendor are coached; find one independently if the vendor is critical.
5. **Security review** — questionnaires (SIG/CAIQ-lite), report review, DPA redline for critical vendors.
6. **Commercial negotiation** — price at OUR volume (not list), growth caps, auto-renewal limits, termination for convenience.
7. **Decision + ADR** with scores and rejected candidates' reasons.

---

# 5. Contract Checklist (Legal + Engineering Co-Review)

- [ ] Data processing terms: purpose limits, subprocessors list, breach notification timeline
- [ ] Data export: format, timing, assistance on exit; deletion certificate on termination
- [ ] SLA: uptime %, remedies (credits), and whether credits are worth anything to us
- [ ] Price protection: renewal caps (e.g., ≤7% annually), tier definitions in writing
- [ ] Termination: notice period, data retrieval window post-termination
- [ ] Security: incident notification (≤72h), audit rights for critical vendors
- [ ] IP: our data is ours; no training on our data without consent (for AI services)
- [ ] Liability: caps acceptable relative to the risk this vendor carries

---

# 6. Ongoing Vendor Management

- **Critical vendors:** quarterly health check (status, releases, support quality, cost vs projection).
- **Annual:** re-run the quick screen; verify certifications still current; confirm data export still works (test).
- **Usage review:** shelfware detection — pay-for-but-unused seats/features get cut at renewal.
- **Concentration risk:** count how many critical functions depend on one provider; a single incident hitting them all is a portfolio risk — document the blast radius.

---

# 7. Decision Rules

- Trial scores within10 points → prefer the vendor with better exit terms and support during trial (treatment during trial predicts treatment during contract).
- Single-vendor recommendation without a shortlist → reject the process, not the vendor.
- Critical vendor without a tested export → not ready for critical status.
- "Everyone uses them" → not evidence; scale and use-case fit must be argued.
- Renewal without evaluation → default NO on auto-renewal; make renewals conscious decisions.

---

# 8. ADR Contents

- Requirements + shortlist + scored rubric with evidence
- Security/compliance outcome
- TCO model at our volume
- Contract terms deviating from standard (with risk notes)
- Exit plan summary
- Rejected candidates + reasons (for future recall)

---

# 9. Verification

- Trial included our real scenarios (evidence: the trial artifacts exist).
- Export tested within first60 days of adoption for critical vendors.
- Cost at month6 within ±20% of model (variance explained).
- Renewal decisions documented — zero silent auto-renewals above threshold.

---

END OF DOCUMENT
