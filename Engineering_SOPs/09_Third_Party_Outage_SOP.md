# THIRD-PARTY OUTAGE SOP

Version: 1.0
Status: Official
Phase: 11 — Engineering SOPs
Authority: Mandatory

---

# Purpose

Respond when an external dependency fails — detect, assess, work around, communicate, and harden — so a vendor's bad day doesn't become an unbounded outage of ours.

---

# Scope

Outages and degradation of: cloud provider services, payment processors, auth providers, email/SMS providers, APIs (maps, AI, data feeds), CDN, package registries, any external system our product depends on.

---

# Roles

- **On-call** — detects, assesses, executes workarounds.
- **Incident commander** — if impact warrants full incident (per severity matrix).
- **Communications lead** — external messaging (per Incident Communication SOP).
- **Vendor manager / owner** — contacts vendor, tracks their incident, negotiates credits if SLA breached.
- **Platform** — owns permanent hardening actions.

---

# Prerequisites

- [ ] Dependency inventory: what externals we call, criticality tier, owner, fallback status (reviewed quarterly)
- [ ] Vendor status-page links + notification subscriptions for critical vendors
- [ ] Feature flags exist for key integrations (disable-able without deploy)
- [ ] Fallbacks defined where required by criticality (per Resilience patterns — fallback spec)
- [ ] Runbooks: per-vendor disable/degrade steps

---

# Procedure

## 1. Detect

- Symptoms: error spikes with external-call signatures (timeouts,429/5xx from vendor), dashboards by dependency, vendor status alerts.
- Confirm: is it us or them? Check vendor status page FIRST, then isolated test call from our environment, then error-pattern analysis (all tenants? specific region/plan?).
- Avoid the classic trap: debugging our code for an hour while the vendor is down — dependency-tagged metrics exist precisely for this.

## 2. Classify Impact

| Tier | Meaning | Response |
|---|---|---|
| Critical dependency down | Core user flows blocked (payments, login) | Full incident process + workaround priority |
| Degraded dependency | Feature degraded, core works | Feature-flag off or degrade path; monitor |
| Non-critical down | Nice-to-have affected | Ticket + notify owner; no incident |

Severity follows OUR user impact, not the vendor's severity label.

## 3. Mitigate (Options in Order)

1. **Feature flag off** — disable the dependent feature cleanly (message users honestly: "X temporarily unavailable").
2. **Fallback path** — cached data, alternate provider (if dual-sourced), degraded mode per design.
3. **Queue and retry later** — for non-interactive work (defer emails, batch jobs) — with visible pending state to users.
4. **Manual process** — time-boxed concierge for critical B2B flows (with explicit end date — temporary manual ≠ permanent ops).
5. **Wait** — only if user impact is acceptable to ride out (IC's call, communicated).

NEVER: silently retry-storm the vendor (makes their outage worse, burns our resources); pretend the feature works (fake success states destroy trust).

## 4. Track the Vendor

- Vendor manager monitors their status page + support channel; records their timeline for our postmortem.
- Record SLA-breach evidence (timestamps) if credits apply.
- Internal updates at cadence per Incident Communication SOP — mention "external dependency" without naming until verified (naming a vendor incorrectly has legal weight).

## 5. Recover

- When vendor recovers: restore in controlled order (flags on gradually, watch error rates, drain queued work with monitoring).
- Do NOT trust vendor "resolved" instantly — verify with canary calls before full restore.
- Post-restore: watch for backlog effects (queue drain storms, rate limits).

## 6. Harden (Post-Incident)

- Root-cause: our detection gap? missing fallback? single-vendor risk?
- Actions from the dependency inventory review: add fallback, add alert on dependency error rate, dual-source if it keeps recurring, renegotiate SLA.
- Update runbook with what we actually did (it becomes next time's first steps).

---

# Verification

- Detection-to-classification time tracked (target: <10 min for critical deps — dependency dashboards make this possible).
- Feature-flag disable executed successfully during incident (or drill) — time recorded.
- Post-incident hardening items have owners/dates; at least one permanent improvement shipped per Sev-1 external outage.
- Dependency inventory reflects current reality (quarterly review evidence).

---

# Rollback / Escalation

- Impact unclear → classify UP (treat as critical until proven otherwise).
- No fallback exists and impact is critical → IC declares full incident immediately; consider manual process (Section3.4) with exec awareness.
- Recurring vendor failures (3+ in a quarter) → escalate to vendor manager + architecture review: this is now a strategic risk (see Vendor Selection / Develop vs Integrate frameworks), not an ops annoyance.
- Vendor requests data/actions from us during their incident → route through owner; don't hand out access under outage pressure without normal approval.

---

# Related Documents

- Incident Response SOP, Incident Communication SOP, On-Call SOP
- Vendor Selection Framework (exit strategy), Resilience Patterns (fallbacks)
- Feature flag runbook, Monitoring Alert Response SOP

---

END OF DOCUMENT
