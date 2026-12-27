# MONITORING & ALERTING PLAYBOOK

Version: 1.0
Status: Official
Phase: 4 — Engineering Playbooks
Authority: Mandatory

---

# 1. Trigger

A new service is deployed, an existing service changes its critical path, an alert fires more than 3 times in a week with no action taken, or on-call reports alert fatigue. Monitoring is not optional infrastructure — it is the verification layer for every other playbook.

---

# 2. Roles

- **Service Owner** — owns the dashboards, alerts, and runbooks for a service. Named in the service README.
- **On-call Engineer** — responds to pages; provides the feedback loop on alert quality.
- **Observability Lead** — owns the shared tooling, the alert taxonomy, and the monthly noise report. May be a rotating role.

---

# 3. Golden Signals

Every service exposes these four, plus business metrics relevant to its purpose. If a signal cannot be measured, the service is not ready for production traffic.

| Signal | Definition | Typical dashboard |
|---|---|---|
| **Latency** | Time to service a request; always shown as p50, p95, p99 — never mean alone | Per-endpoint, per-status-class |
| **Traffic** | Requests/events per second (or per minute for low-volume) | Per-endpoint; compare to baseline and to the release marker |
| **Errors** | Failed requests as a percentage of total; classified (4xx client, 5xx server, timeout, contract) | Per-endpoint; with top error codes |
| **Saturation** | How full the limiting resource is: CPU, memory, connections, queue depth, disk, rate-limit budget | Per-instance/pod; with headroom to the limit |

**Instrumentation requirements:**
- Every request path emits latency and status; missing status = the request did not complete observably.
- Traces: sample ≥ 5% of requests (100% for payment/auth), propagate `requestId` end to end.
- Structured logs: one line per significant event with `requestId`, `service`, `level`, `event`.
- Business metrics: for each core flow, one counter (e.g., `orders.completed`, `searches.no_results`) so a functional outage shows even when HTTP status is 200.

---

# 4. Alert Design: Symptom vs Cause

**Prefer symptom alerts.** A symptom alert fires when users are hurting. A cause alert fires when a machine is unhappy — often before users are affected, but often not.

| Type | Example | Page? |
|---|---|---|
| Symptom | Error rate on `/checkout` > 1% for 5 min; p95 latency > budget for 10 min; business counter flat for 15 min during business hours | Yes (if user impact) |
| Cause | Pod CPU > 90% for 10 min; disk > 85%; queue depth > 10k; certificate expiring in 14 days | Only if it will cause a symptom soon; otherwise ticket |

**Rules:**
1. Every page must be answerable with "what are users experiencing?" If the answer is only "a machine is red," it should be a ticket or dashboard annotation, not a page.
2. Cause signals feed dashboards and tickets. They page only when a causal chain to user impact is documented (e.g., disk at 85% → 4 hours to full → writes fail → checkout down; the page is on projected time-to-impact).
3. Every alert has a **runbook link** (Section 6). An alert without a runbook is a notification, not an alert — it goes to a ticket queue, not the pager.
4. Alerts are versioned with the service; adding an alert is a PR, reviewed by the Service Owner, with the threshold's rationale in the description.

---

# 5. Severity and Routing

| Alert severity | Meaning | Route | Response time |
|---|---|---|---|
| Page (P1) | Users are affected or will be within the stated window | Pager (primary on-call), secondary notified for SEV1-class | 5 minutes |
| Ticket (P2) | Degraded capacity or early warning; no user impact yet | Ticket queue, next business day | 1 business day |
| Info | Informational, trend, capacity planning | Dashboard / weekly digest | None |

**Routing rules:**
- Route by service ownership (CODEOWNERS / service catalog), not by whoever set up the alert.
- Business-hours vs after-hours routing stated per alert. Anything that can page after hours must justify it.
- Escalation: no ack in 5 minutes → secondary on-call; no ack in 10 minutes → Engineering Lead (SEV1-class) or next shift (otherwise).
- Maintenance windows: scheduled deploys/migrations mute the affected alerts with an explicit window (start, end, owner) — never a blanket "mute all" longer than 2 hours without Engineering Lead approval.

---

# 6. Runbook Linking

Every page-worthy alert has a runbook. Runbook minimum content (can live in the service repo as `docs/runbooks/<alert-name>.md`):

1. **What this alert means** in one sentence, including the likely user impact.
2. **First 5 minutes:** the exact commands/queries/dashboards to open, in order.
3. **Triage decision tree:** if X → check Y; if Z → escalate to W.
4. **Known causes** with historical frequency (from past incidents).
5. **Mitigations** ranked by speed: rollback command, flag toggle, scale command, failover.
6. **When to escalate** and to whom.
7. **Link** to the most recent related incident/postmortem.

Runbooks are reviewed at least quarterly and whenever the service's topology changes. A runbook older than 6 months with no review note is treated as untrusted.

---

# 7. Alert Tuning (Reducing Noise)

Noise is measured: **actionability** (what fraction of alerts led to a real intervention?) and **precision** (what fraction of pages were true positives?).

**Targets:**
- Precision ≥ 90% of pages (≤ 1 false page per 10 pages).
- Each on-call engineer pages ≤ 2 times per week on average (excluding genuine incidents).
- Zero alerts that are never opened or never acted upon for 30 days.

**Tuning procedure (monthly, Observability Lead + on-call feedback):**

1. **Collect the data:** alert firings, acks, actions taken, false-positive tags, time-to-resolve for the last 30 days.
2. **Kill list:** any alert with 0 actions in 30 days is deleted or downgraded to a dashboard metric. Justify in the PR; deletion is the default.
3. **Threshold review:** for alerts firing > 5×/week, check whether the threshold reflects a real user-impact boundary or an arbitrary round number. Move thresholds to impact-derived values (e.g., error rate at the level where support tickets start) or widen windows.
4. **Window review:** flapping (on/off) indicates the window is too short relative to the signal's variance; lengthen it or add hysteresis (fire at 1%, clear at 0.5%).
5. **Grouping/deduplication:** one incident, one page. Group by root signal (e.g., all "checkout errors" across pods into one alert with pod detail in the payload).
6. **Correlation suppression:** if a known upstream (cloud region, payment provider) is down, downstream alerts for that upstream are auto-suppressed with a banner, not paged individually.
7. **Record every change:** alert name, old/new threshold, rationale, expected effect, review date.

**Feedback loop:** every on-call shift ends with a 2-minute note on alert quality (none needed / noisy / missed something). Missed detections (an incident with no alert) are top priority for the next tuning cycle and update the selection of what we alert on.

---

# 8. Dashboard Standards

- **Four golden signals** on the service's first dashboard, top row, with release markers.
- **RED/USE** views available: Rate, Errors, Duration (request view); Utilization, Saturation, Errors (resource view).
- **Customer journey dashboard** for each critical flow, aggregating across services (login, checkout, search).
- Dashboards are code (JSON/YAML in repo) where the tool supports it, so changes are reviewed.
- Every dashboard has a description: owner, purpose, and "if this is red, do X."

---

# 9. Escalation

| Condition | Escalate to | Time |
|---|---|---|
| An incident occurred with no corresponding alert | Observability Lead + Service Owner; new alert or detection gap ticket | Within 2 business days |
| Page precision < 70% in a month | Observability Lead runs an out-of-cycle tuning session | Within 1 week |
| On-call reports > 5 pages/week from non-incidents | Engineering Lead reviews alert budget for the team | Same week |
| Service has no golden-signal dashboards | Service Owner; blocking for new-service readiness checklist | Before next release |
| Runbook missing or stale at page time | Service Owner writes it during the incident's quiet phase; alert stays but marked degraded | Within 3 business days |

---

# 10. Verification

- All four golden signals present with dashboards and release markers.
- Every page-worthy alert links to a runbook reviewed within 6 months.
- Monthly tuning report: precision, pages/on-call/week, kill-list actions taken.
- Missed-detection review completed for any incident without an alert.

---
END OF DOCUMENT
