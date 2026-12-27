# DATABASE & SQL PROMPTS

Version: 1.0
Status: Official
Phase: 7 — AI Prompt Library
Authority: Mandatory

---

# Purpose

Prompts for schema design, query writing, optimization, and migration — with safety rails against destructive suggestions.

---

# 1. Schema Design Prompt

```
You are a senior database architect.

Design a schema for: [describe the domain and entities].

Constraints:
- Engine: [PostgreSQL 16 / MySQL8 / etc.]
- Expected scale: [rows per table at12 months]
- Access patterns: [list the top5 queries the app runs]
- Consistency needs: [strong / eventual]

Output:
1. Tables with columns, types, constraints, and indexes
2. Relationships (FKs) with cardinality
3. Rationale for every index (which query it serves)
4. Trade-offs you considered and rejected
5. Migration steps to create it safely

Do not include soft-delete or audit columns unless I ask — but list them as optional recommendations separately.
```

---

# 2. Query Optimization Prompt

```
Analyze this SQL for performance problems:

[PASTE SQL + EXPLAIN ANALYZE output if available]

Table sizes: [row counts]
Current indexes: [list]

Identify:
1. Full scans and why they happen
2. Missing indexes (with exact CREATE INDEX statement)
3. N+1 patterns or row-at-a-time logic
4. Incorrect statistics assumptions
5. Expected impact of each fix (high/medium/low)

Order fixes by impact/effort. Do not suggest indexes on every column — justify each one against the write cost.
```

---

# 3. Migration Safety Prompt

```
Review this schema migration for production safety:

[PASTE migration]

Checklist:
- Is it reversible? Provide the down migration.
- Does it lock tables? Estimate lock duration at [N] million rows.
- Expand-contract compatible? (safe to run while old code still runs)
- Data backfill needed? Batched strategy?
- Will it fail on existing dirty data? How to pre-validate?

Output: SAFE / RISKY / BLOCKED with reasons, then a corrected migration if needed.
```

---

# 4. N+1 Detection Prompt

```
Review this code for N+1 query patterns and query fan-out:

[PASTE repository/service code]

For each occurrence:
- The exact line
- How many queries it issues at scale (worst case)
- The fix (batch query, JOIN, DataLoader, single aggregate)
- Any semantic change the fix introduces

Finish with a summary table: location | queries now | queries after fix.
```

---

# 5. Index Advisor Prompt

```
Given these three queries and their frequencies:

[PASTE queries + frequency]

Current indexes: [list]
Write volume: [inserts/updates per second]

Recommend a minimal index set. For each index:
- Columns and order, with reasoning (equality first, then range, then sort)
- Which query it accelerates
- Write amplification cost
- Whether a partial or covering index is better here

Explicitly say which suggested indexes you would NOT add and why.
```

---

# 6. Data Integrity Prompt

```
Review this code path for data integrity risks:

[PASTE code that writes to the database]

Check:
- Transactions: correct boundaries, isolation level, retry on conflict?
- Race conditions (check-then-act, double-charge, duplicate rows)?
- Partial failure handling — is anything half-written?
- Constraint reliance vs application-only checks?
- Idempotency for retried requests?

For each risk: scenario, likelihood, impact, concrete fix.
```

---

# 7. SQL Explanation Prompt

```
Explain this SQL to a mid-level engineer:

[PASTE SQL]

Cover:
1. What it returns, in plain language
2. Join types and why each is used
3. Window functions / CTEs purpose
4. Performance characteristics (approximate complexity)
5. Edge cases where results surprise people (NULLs, duplicates, timezones)

Keep it under200 words per section. Use one concrete example input → output.
```

---

# 8. Anti-Patterns (Never Prompt For)

- "Write a DELETE without WHERE" — always require WHERE + row count verification first.
- "Drop this column" — require dependency scan first.
- "Fix the slow query" without EXPLAIN — refuse; demand evidence first.
- Auto-generated indexes without write-cost reasoning.

---

# 9. Quality Checklist

- [ ] Migration prompts demand reversibility
- [ ] Optimization prompts demand EXPLAIN evidence
- [ ] Schema prompts demand access-pattern grounding
- [ ] Every index suggestion has a query it serves
- [ ] Destructive operations always gated by backup + verification steps

---

END OF DOCUMENT
