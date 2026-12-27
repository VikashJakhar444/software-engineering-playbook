# OBSERVABILITY PATTERNS

Version: 1.0
Status: Official
Phase: 9 — Patterns Library
Authority: Mandatory

---

# Purpose

Patterns for logs, metrics, and traces that answer questions during incidents — structured logging, correlation IDs, label discipline, and SLI/SLO thinking.

---

# 1. The Three Signals (And Their Questions)

| Signal | Answers | Store | Retention |
|---|---|---|---|
| Logs | WHAT happened, in detail | Central log system | Days–months by tier |
| Metrics | HOW MUCH/HOW OFTEN, trends, alerts | Time-series DB | Months–years |
| Traces | WHERE in the flow it went/slowed/failed | Trace backend | Sampled, hours–days |

Dashboards use metrics (trends), investigations drill into logs (detail) and traces (path). Build all three from day one for anything user-facing — retrofitting during an incident is too late.

---

# 2. Structured Logging (JSON, Not Strings)

Every log line: JSON with fixed fields — never parseable-only-by-regex prose.

Required fields on every line:

```
timestamp, level, message, service, environment,
trace_id, span_id,           ← correlation (Section3)
tenant_id (where applicable),
event (stable name: "order.placed"), 
error.type, error.stack (when error)
```

Rules:

- Events named consistently (`http.request.completed`, not "done" / "finished" / "ok" in different services).
- Log at boundaries: request entry/exit, job start/end, external calls, state transitions — not every loop iteration.
- Levels with discipline: ERROR = someone must act; WARN = investigate trends; INFO = lifecycle events; DEBUG = development (off in prod by default).
- Never log: secrets, tokens, passwords, full PII (log IDs, not payloads; masking at the logging framework level, not by developer discipline).

---

# 3. Correlation IDs (Trace Propagation)

- Generate `trace_id` at ingress (or accept from trusted gateway), propagate through: HTTP headers, async message envelopes, scheduled jobs.
- Log lines and trace spans share the id → one incident = one id search shows the whole story.
- Causation ids in messages: `causation_id` links effect to originating cause across async boundaries.
- Verify propagation with a canary request in CI (assert id present downstream) — propagation silently breaks when a library drops headers.

---

# 4. Metrics Design (Cardinality Discipline)

- Naming: `namespace_name_unit` (http_request_duration_seconds, db_pool_connections_active).
- Types: counter (monotonic events), gauge (current value), histogram/summary (distributions — ALWAYS percentiles, not averages, for latency).
- **Label cardinality is the budget:** labels like user_id, request_id → unbounded time-series explosion. Use bounded labels only (route template `/users/:id`, method, status, tenant-tier — NOT tenant_id unless tenant count is small and bounded).
- Derived rates: alert on rates/percentiles over windows, not raw spikes (single blip ≠ incident).
- RED/USE method for services: Rate, Errors, Duration per service; Saturation, Use for infrastructure.

---

# 5. SLI / SLO / SLA

- **SLI:** the measured metric (e.g., % requests <300ms, availability = good/total).
- **SLO:** the target for a window (e.g.,99.9% over30 days) — internal commitment.
- **SLA:** the contract with consequences (credits) — set SLOs TIGHTER than SLAs (internal buffer).
- **Error budget:**1−SLO = allowed failure; spend it consciously — if budget exhausted, stability work freezes feature work (the classic agreement).
- Alerts: burn-rate alerts on SLO windows (fast burn pages, slow burn tickets) — not raw threshold alerts on every metric.

---

# 6. Dashboards (Incident-First Design)

Every service gets a golden dashboard, in this order:

1. Traffic + error rate + latency percentiles (RED) — top panel
2. Saturation: CPU, memory, connections, queue depth, lag
3. Dependencies: downstream latency/error panels
4. Business metrics relevant to the service (orders/min, signups)
5. Recent deploys annotated on all time-series (deploy markers — the #1 "what changed?" aid)

Dashboard rule: every panel should support a question an on-call engineer actually asks. No vanity panels.

---

# 7. Log Retention & Tiering

- Hot (searchable):7–30 days for all services.
- Warm:1–6 months for security/audit and debugging recurring issues.
- Cold/archive: per compliance (often1+ years for audit-relevant) — object storage, queryable on demand.
- PII-bearing logs: shortest retention that satisfies purpose; purge jobs verified.
- Cost control: debug-level verbose logs are prod-off; sampling high-volume info logs (e.g.,1%) where counts matter more than completeness.

---

# 8. Alert Design (Symptom > Cause)

- Page on SYMPTOMS users feel: error rate, latency SLO burn, checkout failures.
- Ticket on CAUSES: disk filling, cert expiry, replication lag (unless it's already user-facing).
- Every alert must link to a runbook (alert without runbook = noise generator).
- Alert review monthly: pages that didn't need waking someone = demote; missed issues = add.
- Silence with reason and expiry — never blanket-silence a service.

---

# 9. Anti-Patterns

- String-concat logs ("user123 did thing at...") — unqueryable.
- Unbounded label dimensions on metrics.
- Averages for latency (p99 hides the pain your worst users feel).
- Logging everything at INFO (signal drowned).
- Dashboards without deploy markers.
- Alerts on metrics nobody has defined an action for.
- Traces sampled at100% forever without cost review (or0% so investigations are impossible) — make sampling deliberate.

---

# 10. Verification

- Canary trace: one request's id found in every service it touched (automated check).
- Log schema validation in CI (structured fields present, no forbidden PII fields).
- Metric cardinality report: no metric exceeding label budget (alert on growth).
- Incident drill: given only dashboards + logs + traces, engineer identifies root cause of a seeded failure within15 minutes.
- Every pageable alert has a runbook link (CI check on alert config).

---

END OF DOCUMENT
