# AI REVIEW ENGINE FOUNDATION

Version: 1.0
Status: Official
Phase: 8 — AI Review Engine
Authority: Mandatory

---

# 1. Purpose

This document defines what an AI Review Engine is, how it divides labor with humans, and what governs its authority.

An AI Review Engine is an automated system that inspects code, design, tests, and documentation, then emits structured findings before human review begins.

It is not a replacement for human judgment. It is a force multiplier for it.

---

# 2. Definition

An AI Review Engine has four properties:

- **Input:** a diff, a file set, or a whole repository.
- **Checks:** a configured set of rules, prompts, and scanners.
- **Output:** findings with severity, location, and suggested remediation.
- **Disposition:** each finding ends as fixed, acknowledged, dismissed, or escalated.

Anything that produces free-form prose without locations and severities is a chat assistant, not a review engine.

---

# 3. Human + AI Division of Labor

| Concern | AI Role | Human Role |
|---|---|---|
| Syntax and lint | Detect | Ignore (already automated) |
| Naming and style | Suggest | Decide |
| Error handling gaps | Flag | Judge severity |
| Security smells | Flag with evidence | Confirm exploitability |
| Architecture and trade-offs | Surface options | Decide |
| Business correctness | Cannot verify | Verify against requirements |
| Merge approval | Never | Always |

Rules of engagement:

1. AI suggests. Human decides.
2. AI may block only when configured as a gate and only for machine-checkable rules.
3. AI may never approve its own generated code.
4. Every AI-authored comment must be labeled as AI-generated.

---

# 4. Trust Model

The trust model is layered by evidence strength.

- **Level 0 — Deterministic:** linters, type checkers, SAST. Zero discretion. Trust fully.
- **Level 1 — Heuristic:** pattern matchers, complexity thresholds. Trust with occasional noise.
- **Level 2 — Model inference:** LLM review findings. Trust as advisory unless confirmed by a human or a deterministic check.
- **Level 3 — Judgment:** architecture, product, and risk decisions. Human only.

Calibration rule: a Level 2 finding is promoted to a gate only after its precision exceeds 90% over 30 days of measured outcomes (see `12_Metrics_&_Feedback_Loop.md`).

---

# 5. Review Dimensions

The engine evaluates seven dimensions. Every finding maps to exactly one.

| ID | Dimension | Primary File |
|---|---|---|
| D1 | Correctness | `02_Code_Review_Configuration.md` |
| D2 | UI and Design | `03_UI_&_Design_Review_Configuration.md` |
| D3 | Security | `04_Security_Review_Configuration.md` |
| D4 | Testing | `05_Test_Coverage_Review.md` |
| D5 | Documentation | `06_Documentation_Review.md` |
| D6 | Performance and Resilience | `08_Reviewer_Prompts_&_Roles.md` |
| D7 | Maintainability | `07_Scoring_Rubrics_&_Gates.md` |

---

# 6. Non-Goals

The engine does not:

- Rewrite large blocks of code unsolicited.
- Replace design reviews or threat modeling workshops.
- Make merge decisions autonomously.
- Learn repository secrets or send source code to third-party models without approval.
- Score developers as individuals.

---

# 7. Operating Principles

1. **Diff-scoped by default.** Review what changed. Full-repository runs are scheduled, not per-PR.
2. **Evidence over assertion.** Every finding cites a file, line, and the rule that fired.
3. **Noise is a defect.** A finding that is routinely dismissed is a broken rule, not a stubborn engineer.
4. **Gates are earned.** Advisory first, gated second, and only with measured precision.
5. **Fail closed on security, fail open on style.** Security findings block. Style findings comment.
6. **Deterministic checks run before model checks.** Cheaper, faster, and more trustworthy.

---

# 8. Folder Index

| File | Scope |
|---|---|
| `00_AI_Review_Engine_Foundation.md` | This document |
| `01_Review_Pipeline_Architecture.md` | Stages, gating, state flow |
| `02_Code_Review_Configuration.md` | Default code checks and output format |
| `03_UI_&_Design_Review_Configuration.md` | Design tokens, a11y, visual review |
| `04_Security_Review_Configuration.md` | OWASP-driven security prompts |
| `05_Test_Coverage_Review.md` | Untested paths, test quality |
| `06_Documentation_Review.md` | Docs-code drift, README, changelog |
| `07_Scoring_Rubrics_&_Gates.md` | Rubrics, aggregate score, merge gates |
| `08_Reviewer_Prompts_&_Roles.md` | System prompts per reviewer role |
| `09_Findings_Triage_&_Workflow.md` | FP handling, SLA, deduplication |
| `10_CI_Integration.md` | CI wiring, status checks, PR comments |
| `11_Human_in_the_Loop.md` | Mandatory human review and escalation |
| `12_Metrics_&_Feedback_Loop.md` | Precision, recall, tuning cadence |
| `13_Regression_Prevention.md` | Incidents into permanent rules |
| `14_Ethics_&_Bias_Checks.md` | Fairness, privacy, transparency |

---

# 9. Adoption Sequence

1. Adopt `01` pipeline stages with lint and static only.
2. Enable AI code review in advisory mode (`02`).
3. Configure scoring and gates (`07`).
4. Add security (`04`), tests (`05`), docs (`06`) dimensions.
5. Wire CI (`10`) and triage workflow (`09`).
6. Enable metrics (`12`) and promote gates only on measured precision.

Skipping step 3 produces an engine that blocks merges for unknown reasons. That fails adoption.

---

END OF DOCUMENT
