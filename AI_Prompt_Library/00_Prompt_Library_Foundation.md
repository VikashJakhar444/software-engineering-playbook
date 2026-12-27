# PROMPT LIBRARY FOUNDATION

Version: 1.0
Status: Official
Phase: 7 — AI Prompt Library
Authority: Mandatory

---

# 1. Purpose

This folder is the governed collection of prompts used for software engineering work. Prompts are treated as production assets: versioned, reviewed, tested, and owned. Ad-hoc one-shot prompts are discouraged; reusable prompts live here.

---

# 2. Anatomy of a Good Prompt

Every prompt has six parts. Omitting one is the most common cause of poor output.

| Part | Purpose | Example |
|---|---|---|
| **Role** | Sets expertise and lens | "You are a senior Go engineer reviewing a billing service." |
| **Context** | What the model needs to know it can't infer | "Repo uses Go 1.22, pgx v5, hexagonal architecture. Money is stored as integer cents." |
| **Task** | The single concrete request | "Review the diff below for correctness and security issues." |
| **Constraints** | Hard limits and rules | "Do not modify files. Do not suggest renaming public APIs. Response ≤ 400 words." |
| **Input** | The actual material | Code block, diff, log excerpt, file path list |
| **Output format** | Exact shape of the answer | Markdown table with columns: Severity, File, Issue, Fix |

Template:

```
Role: ...
Context: ...
Task: ...
Constraints: ...
Input:
...
Output format: ...
```

Fill every row. If a row is empty, delete it — do not write "none".

---

# 3. Prompt Quality Checklist

Before adding a prompt to this library, verify:

1. **Specific**: names exact files, functions, languages, versions — no "the code".
2. **Single-purpose**: one primary task per prompt. Split compound requests.
3. **Bounded output**: word limit, section structure, or table schema stated.
4. **Constraints explicit**: what NOT to do is stated (scope limits).
5. **Failure modes covered**: states what to do when information is missing ("If X is unknown, say so; do not guess").
6. **No ambiguity**: every pronoun has a clear antecedent; no "it", "this", "appropriate" without definition.
7. **Examples where useful**: one good input/output pair for non-obvious formats.
8. **Tested**: at least 3 real inputs produce acceptable output before publication.
9. **Versioned**: semver in the header; breaking output-format changes are major.
10. **Owned**: a named maintainer in the file header.

---

# 4. How to Organize This Library

- Files are numbered by domain (`02_Code_Generation_Prompts.md` …). Follow the index in §5.
- Each prompt inside a file has: a stable ID, a name, the full prompt text in a fenced block, and a "when to use / when not to use" note.
- ID format: `<domain>-<nn>` (e.g., `DBG-03`).
- Prompts are stored as plain text inside markdown so they can be copied verbatim. Machine-readable copies (`.prompt` files) may be generated but are not the source of truth.
- Deprecated prompts stay in place with a `DEPRECATED:` banner and a successor link for ≥2 releases.

---

# 5. Testing Prompts

1. **Golden set**: each prompt ships with ≥3 test inputs and expected-output criteria (see `18_Prompt_Evaluation_&_Testing.md`).
2. **Run on change**: any edit to a prompt re-runs its golden set; results recorded in the PR.
3. **Score**: outputs scored against the criteria (correctness, format compliance, constraint adherence).
4. **A/B**: when changing a prompt, compare old vs new on the same golden set before merging.
5. **Regression**: monthly re-run of the full library against current model versions; model upgrades can change behavior.

---

# 6. Index of This Folder

| File | Title |
|---|---|
| `00_Prompt_Library_Foundation.md` | Prompt Library Foundation |
| `01_Prompt_Engineering_Principles.md` | Prompt Engineering Principles |
| `02_Code_Generation_Prompts.md` | Code Generation Prompts |
| `03_Code_Review_Prompts.md` | Code Review Prompts |
| `04_Refactoring_Prompts.md` | Refactoring Prompts |
| `05_Debugging_Prompts.md` | Debugging Prompts |
| `06_Test_Generation_Prompts.md` | Test Generation Prompts |
| `07_Documentation_Prompts.md` | Documentation Prompts |
| `08_Architecture_Prompts.md` | Architecture Prompts |
| `09_Database_&_SQL_Prompts.md` | Database & SQL Prompts |
| `10_Frontend_&_UI_Prompts.md` | Frontend & UI Prompts |
| `11_Security_Review_Prompts.md` | Security Review Prompts |
| `12_Performance_Prompts.md` | Performance Prompts |
| `13_Product_&_PRD_Prompts.md` | Product & PRD Prompts |
| `14_Research_&_Summarization_Prompts.md` | Research & Summarization Prompts |
| `15_Data_&_Analytics_Prompts.md` | Data & Analytics Prompts |
| `16_DevOps_&_ChatOps_Prompts.md` | DevOps & ChatOps Prompts |
| `17_Context_Management.md` | Context Management |
| `18_Prompt_Evaluation_&_Testing.md` | Prompt Evaluation & Testing |
| `19_Safety_&_Guardrails.md` | Safety & Guardrails |

Read order for new users: `01` → `17` → the domain file for your task → `18` before editing anything.

---
END OF DOCUMENT
