# ETHICS & BIAS CHECKS

Version: 1.0
Status: Official
Phase: 8 — AI Review Engine
Authority: Mandatory

---

# 1. Purpose

This document defines the ethical constraints on the review engine: fairness in suggestions, privacy of code and data, and transparency about AI authorship.

---

# 2. Fairness in Code Suggestions

The reviewer must not introduce or reinforce bias.

Prohibited suggestion patterns:

- Naming suggestions that impose gendered, ethnic, or cultural assumptions (e.g., renaming to stereotyped placeholders like "John Doe" exclusively; prefer neutral `user_a` / `participant_1` in examples).
- Heuristics that treat names, locales, or language patterns as proxies for skill or seniority in any generated content.
- Sorting, ranking, or recommendation logic suggestions that omit fairness review when the diff touches ranking of people (candidates, sellers, applicants).
- Default assumptions that users are in a single locale, timezone, currency, or ability profile.

Required checks when a diff touches human-facing ranking, matching, or eligibility logic:

1. Identify the attributes used in scoring.
2. Flag protected attributes or direct proxies as `high`.
3. Require a documented fairness evaluation before merge (human sign-off).
4. Suggest logging of score distributions for ongoing monitoring.

---

# 3. Biased Code Suggestions — Specific Triggers

| Trigger | Action |
|---|---|
| Suggestion relies on gendered example data | Rewrite with neutral data; finding is invalid as proposed |
| Suggestion optimizes for a majority user group only | Add counter-case (accessibility, low-bandwidth, non-Latin scripts) |
| Suggestion adds "flexibility" that bypasses a control | Flag as potential control bypass, escalate |
| Suggestion uses name/email pattern matching for validation | Flag as exclusionary; suggest format-agnostic validation |
| Sentiment or toxicity scoring added | Require documented model card and error-rate review |

Language examples in prompts and docs use diverse, non-stereotyped names and roles.

---

# 4. Privacy — No PII in Prompts

Hard rules:

1. Before prompt assembly, run PII detection on the diff and context.
2. Detected PII (emails, phone numbers, national IDs, addresses, financial account numbers, health data, auth tokens) is masked: `user@example.com` → `<EMAIL:HASH8>`.
3. Masking is lossless for review purposes — the reviewer sees type and position, not the value.
4. If PII cannot be masked without destroying reviewability, the file is excluded from AI review and flagged for human-only review.
5. Findings must never echo masked values back in plain text.
6. Prompt logs are not persisted; only rule IDs, severities, and hashes are stored.

Prohibited data in prompts:

- Production database contents or dumps.
- Customer records of any kind.
- Secrets (handled by Stage 2 before AI runs).
- Personal data of employees (HR data, performance notes).
- Data under legal hold or contractual confidentiality restrictions.

---

# 5. Data Handling and Retention

| Data | Retention | Location |
|---|---|---|
| Source code sent to provider | Not retained by engine; provider retention per agreement | Approved provider region |
| Findings records | 13 months | Findings store |
| Prompt payloads | Not persisted | — |
| Aggregated metrics | 24 months | Metrics store |
| Calibration samples | 12 months | `.review/calibration/` |

Repositories classified `restricted` require an on-premise or fully private model endpoint; otherwise AI review is disabled for them (`11` §6).

---

# 6. Transparency — Labeling AI Authorship

Every AI-authored artifact is labeled:

- PR comments begin with `[AI]`.
- Inline review threads carry an `AI-assisted` badge.
- The report footer states rule pack and prompt versions.
- Findings JSON includes `"author": "review-engine"` and `"prompt_version"`.
- Generated test or doc suggestions offered for commit are labeled in the suggestion text.

Humans must not post AI findings as their own observations. When a human adopts an AI finding, the finding remains labeled AI-origin; the human is recorded as `triaged_by`.

---

# 7. Accountability and Contestability

1. Any engineer may contest a finding through the protocol in `11` §8.
2. Contest outcomes are recorded and feed precision metrics.
3. The engine owner team publishes the quarterly fairness/privacy review:
   - FP rates disaggregated by repository and team (to detect uneven noise burden).
   - Volume of masked-PII exclusions.
   - Any incidents involving data exposure through prompts (target: zero).
4. No individual-level performance scoring is derived from engine findings.

---

# 8. Model and Prompt Governance

- Prompts are reviewed for bias and privacy content before version bumps (`08` §11).
- Third-party model changes require re-validation on the benchmark set and a privacy review.
- Automated decisions that materially affect people (ranking, eligibility) always retain a human decision point.

---

# 9. Violation Response

| Violation | Response |
|---|---|
| PII found in a prompt log | Incident; disable logging; notify privacy owner within 24 h |
| Unlabeled AI comment posted | Correct immediately; process review |
| Biased suggestion shipped | Revert; add rule; calibration entry |
| Restricted repo reviewed by non-approved model | Disable for the repo; audit what was sent |

---

END OF DOCUMENT