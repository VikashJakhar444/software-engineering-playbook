# DEVELOP VS INTEGRATE FRAMEWORK

Version: 1.0
Status: Official
Phase: 5 — Decision Frameworks
Authority: Mandatory

---

# Purpose

Decide whether a capability should be developed in-house, integrated via third-party (SaaS/API), adopted as open source, or composed as a hybrid — finer-grained than Build vs Buy, per-capability.

This framework answers "integrate an API" vs "develop the feature" vs "adopt an OSS project" — the HOW of obtaining, where01_Build_vs_Buy answers WHETHER.

---

# 1. Classification

For the capability, place it on two axes:

- **Core vs commodity** — does it differentiate the product or is it expected plumbing?
- **Simple vs deep** — is it a thin operation or a domain with decades of edge cases (payments, tax, email deliverability, maps, identity)?

Commodity + deep → integrate (or buy). Core + deep → develop with eyes open (usually the hardest and most rewarding). Commodity + simple → open source or build thin (small). Core + simple → build (it's cheap and it's yours).

---

# 2. Integration Screening (Gate)

Before choosing an external API:

1. **Data sensitivity** — does PII/secrets cross the boundary? Compliance review required.
2. **Dependency criticality** — if the vendor is down, is our product down? (If yes, design fallback: queue, cache, degrade.)
3. **Contract reality** — SLA, rate limits, pricing at scale, deprecation policy (read the actual terms).
4. **Vendor viability** — funding/age/support responsiveness; acquisitions change terms overnight.
5. **Exit** — data export, API stability, migration effort if they disappear or double prices.
6. **Total cost at our volume** — API pricing models punish success (per-call costs grow with YOU).

Fail any critical gate → integrate differently or develop.

---

# 3. Open Source Adoption Screening

1. Project health: commit frequency, contributor diversity, maintainer count (bus factor ≥2), release cadence.
2. Issue responsiveness: median time to first response on real issues.
3. License fit with our distribution.
4. Production references at our scale class.
5. Security process: advisory handling, CVE response time, dependency hygiene.
6. Fork risk: could we fork and maintain if abandoned? (Cost estimate — usually high; be honest.)
7. Scope creep risk: does it do what we need WITHOUT pulling half its ecosystem?

Adopt with: pinned version, an owner who tracks upstream, and a wrap layer where migration cost would otherwise be high.

---

# 4. Comparison Criteria

| Criterion | Weight |
|---|---|
| Time to production-ready |25 |
| Total cost at projected volume (3-year) |20 |
| Data/compliance posture |15 |
| Control over behavior and roadmap |15 |
| Maintenance burden we inherit |15 |
| Strategic alignment (core axes from Section1) |10 |

---

# 5. Decision Rules

- Deep commodity domains (payments, tax, KYC, maps) → integrate unless regulatory or margin reasons force otherwise. Decades of edge cases are invisible until they hit you.
- Core domain → develop; but extract commodity parts (e.g., billing core is yours, card processing is Stripe's).
- API cost at scale exceeds estimated in-house run cost by >2× → model develop-or-self-host seriously (trigger: the cost model, not frustration).
- OSS adoption where the project IS the product for us (load-bearing) → contribution relationship with maintainers; sponsorship if critical.
- "We'll just integrate" without the Section2 gates → rejected; integration is a commitment, not a shortcut.

---

# 6. Hybrid Patterns (Common and Healthy)

- **In-house orchestration + vendor primitives** — your workflow, their atomic capability.
- **OSS core + managed hosting** — control the code, rent the ops.
- **Vendor core + build the differentiator on top** — e.g., vendor auth, custom authorization logic.
- **Abstraction + two implementations** — where exit risk is real and the boundary is clean (payment provider interface with two adapters).

State the layer YOU own in the ADR. Hybrid failures usually come from owning neither layer fully or owning both accidentally.

---

# 7. ADR Contents

- Classification (core/commodity × simple/deep)
- Gates passed (integration) or OSS health evidence
- Cost model at projected volume for each option
- Data/compliance review outcome
- Chosen layer + ownership statement
- Exit/migration summary
- Review trigger: vendor pricing change, OSS health decline, or annual

---

# 8. Verification

- Integration: fallback path exercised in testing (vendor unavailable → graceful degradation works).
- Cost: actual vs modeled at6 months; alert if actual trends >30% over model.
- OSS: upstream updates consumed on schedule (not stuck3 majors behind); owner named and active.
- Exit: export path tested once for the most critical integration.

---

END OF DOCUMENT
