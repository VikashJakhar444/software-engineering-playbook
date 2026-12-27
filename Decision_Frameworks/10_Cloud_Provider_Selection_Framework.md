# CLOUD PROVIDER SELECTION FRAMEWORK

Version: 1.0
Status: Official
Phase: 5 — Decision Frameworks
Authority: Mandatory

---

# Purpose

Choose a primary cloud provider from workload, team, and exit-cost reality — with multi-cloud treated as a deliberate, expensive posture, not a default virtue.

---

# 1. Default Posture

**One primary provider, used deeply, with a documented exit path.**

Multi-cloud doubles operational surface (double tooling, double expertise, double failure modes) for benefits that rarely apply before enterprise scale. Use multi-cloud only when a concrete constraint demands it: data residency (specific country), acquisition of companies on different clouds, or contractual customer requirements.

---

# 2. Decision Inputs

1. Workload profile: compute-heavy? data/AI-heavy? global edge? spiky?
2. Existing expertise: which cloud does the team already operate?
3. Talent market: can we hire for this cloud in our location?
4. Compliance: SOC2/ISO/HIPAA/PCI needs; data residency countries required.
5. Existing relationships: enterprise agreements, startup credits, acquired vendor commitments.
6. AI/ML needs: which provider's models/services are load-bearing for the product?
7. Cost sensitivity: current spend class; who will manage cost (FinOps capability)?

---

# 3. Provider Fit Heuristics (Verify with Current Research)

| Signal | Points toward |
|---|---|
| Microsoft shop (.NET, Active Directory, enterprise buyers) | Azure |
| AI/ML model selection and generative AI services are core | Provider with the model ecosystem you actually use — validate current offerings |
| Global startup standard, broadest service breadth, largest hiring pool | AWS |
| Google Workspace/data analytics heritage, BigQuery-centric workloads | GCP |
| India/region-specific latency or compliance | Region availability check first, provider second |
| Extreme cost sensitivity with steady predictable load | Compare reserved/committed pricing on all three with YOUR profile |

These are heuristics, not verdicts — a scored evaluation (Section4) with a current cost model overrides them.

---

# 4. Comparison Criteria

| Criterion | Weight | Evidence |
|---|---|---|
| Managed services fit (the specific services we need, at maturity) |25 | Feature check against our architecture |
| Cost model at OUR projected usage |25 | Pricing calculator with realistic profile — not homepage comparisons |
| Team expertise & hiring pool |15 | Skills inventory + local market scan |
| Compliance & residency |15 | Required certifications checklist; region map |
| Reliability posture (region pairs, SLAs, incident history) |10 | Reference architectures; status history |
| Exit cost & portability |10 | What's proprietary (see Section6); export test plan |

---

# 5. Cost Modeling Rules

- Model the profile, not list prices: compute class, storage growth, egress estimates, managed-service markups.
- Include the hidden costs: egress between services, NAT gateways, log ingestion, test environments.
- Apply known discounts conservatively (startup credits expire; reserved instances assume commitment risk).
- Sensitivity check: what happens to cost at10× the load? Which services scale badly in price?
- Revisit quarterly — provider pricing and our usage both drift.

---

# 6. Lock-In Inventory

Explicitly list what is proprietary:

- IAM model and policies
- Managed databases with proprietary features (extensions, serverless behaviors)
- Proprietary compute (Lambda-class functions, container orchestration specifics)
- Queues, topics, and their semantics
- AI services with proprietary APIs
- IaC resources that don't map across providers

For each: how expensive is migration (weeks)? Which abstraction layer (Terraform, Kubernetes, message-bus adapter) reduces it — and is the layer worth its own cost?

Portability has a price too: abstraction layers slow development. Abstract the things on your lock-in list that would be catastrophic to migrate; accept lock-in where migration would be trivial or the service is commodity.

---

# 7. Decision Rules

- Team expertise + hiring reality outweighs marginal service differences at small scale.
- If two providers score within10 points → choose the one the team knows (retraining cost is real).
- A single load-bearing service difference (the one we truly need) can override scores — but state it as THE reason in the ADR.
- Enterprise customer requirement for a specific cloud → treat as constraint (scored as pass/fail), not preference.
- Never choose for "future multi-cloud optionality" alone — that's paying optionality tax today for an option you may never exercise.

---

# 8. ADR Contents

- Inputs (Section2) with compliance checklist
- Scored comparison with cost model attached (assumptions documented)
- Lock-in inventory + abstraction decisions
- Exit path summary: primary data exports, estimated migration weeks
- Review: cost quarterly, provider fit at major architecture change

---

# 9. Verification

- Cost dashboard with per-service attribution exists before month2 (no surprise bills).
- Backup/restore and IaC rebuild tested in a second region of the SAME provider (disaster recovery) — cross-provider is a separate, rarely-needed tier.
- Exit path documented with tested data export for the top2 proprietary services.
- Compliance evidence (certs, DPAs) collected at adoption, not at the first enterprise deal.

---

END OF DOCUMENT
