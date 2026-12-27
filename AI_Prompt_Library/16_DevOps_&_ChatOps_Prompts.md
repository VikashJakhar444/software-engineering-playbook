# DEVOPS & CHATOPS PROMPTS

Version: 1.0
Status: Official
Phase: 7 — AI Prompt Library
Authority: Mandatory

---

# Purpose

Prompts for CI/CD debugging, infrastructure help, log triage, and incident summaries — optimized for fast, evidence-driven operations support.

---

# 1. CI Failure Debug Prompt

```
This CI job failed:

[PASTE error log tail + job config snippet]

Context: [what changed recently — new dep, config, runner image]

Triage in order:
1. Root cause classification: code / config / infrastructure / flaky / upstream
2. The exact line that failed and why (explain the error, don't paraphrase it)
3. Minimal fix (patch/config change)
4. Whether this can be safely re-run now (flaky) or will fail again (deterministic) — with reasoning
5. Prevention: what check would have caught this pre-merge

If log is insufficient, state exactly what additional log/artifact to capture — do not guess a cause.
```

---

# 2. Dockerfile Review Prompt

```
Review this Dockerfile for correctness, security, and size:

[PASTE Dockerfile]

Check:
1. Base image: pinned? official? minimal? current vuln posture (verify with scanner — don't assert CVEs from memory)
2. Layer caching: COPY order, dependency layer separation, cache mounts
3. Multi-stage: build tools excluded from runtime image?
4. Secrets: any ARG/ENV leakage? .dockerignore coverage?
5. User: running as root? USER directive present?
6. Healthcheck, signals (tini/dumb-init for PID1), timezone/certs if needed

Output: issue | severity | exact fix (line-level) | size/security impact.
Then output a corrected Dockerfile with the same build context.
```

---

# 3. Kubernetes Debug Prompt

```
Pod issue: [CrashLoopBackOff / OOMKilled / Pending / not reachable]

Facts:
- K8s version: [ ]
- Manifest or command output:
  [PASTE: kubectl describe pod / logs / events]

Reason:
1. Interpret the events — what the scheduler/kubelet actually said
2. Root cause candidates ranked, each with the confirming command
3. Immediate mitigation (command to run now)
4. Proper fix (manifest change)
5. Whether user impact requires incident declaration

Output runnable kubectl commands. If info is missing, list the exact command to gather it.
```

---

# 4. Log Triage Prompt

```
Triage these logs from [service] during [time window]:

[PASTE log excerpt]

Steps:
1. Timeline: reconstruct what happened in order (dedupe repeated lines)
2. First error in the causal chain (not the last symptom)
3. Error taxonomy: config / dependency / resource / code bug / overload
4. Correlate by trace/request ID if present — does one request span the errors?
5. Severity: user-visible? data loss? degradation only?
6. Next command to run (logs to pull, metrics to check, dependency to ping)

State confidence per conclusion. "Unknown — need X" is an acceptable and preferred output over a fabricated cause.
```

---

# 5. Incident Summary Prompt

```
Draft an incident summary from this raw timeline:

[PASTE chat/notes/timeline]

Format:
1. What happened (2 sentences, plain language, no jargon)
2. Impact: users affected, duration, features, data integrity status
3. Detection: how we found out, detection gap if delayed
4. Timeline: key events only (HH:MM UTC)
5. Root cause (one paragraph — mechanism, not blame)
6. Resolution: what fixed it
7. Action items: prevention + detection, each with owner (UNASSIGNED if not in notes)

Rules: blameless language, no speculation beyond the notes, mark unverified claims [UNVERIFIED].
```

---

# 6. Runbook Step Prompt

```
Write runbook steps for this alert:

Alert: [name + threshold + what it means]
System: [service + architecture summary]
Known fixes from history: [paste if any]

Format:
1. Immediate assessment: what to check first (exact commands/dashboards)
2. Severity confirmation: how to tell page-worthy vs ticket-worthy
3. Mitigation steps: numbered, each with the command and expected output
4. Escalation: who to page and after how long of no progress
5. Verification: how to confirm resolved (metric returns to normal for how long)
6. Link-back: related past incidents, dashboards, code areas

Every step must be executable without interpretation. "Investigate further" is not a step.
```

---

# 7. Capacity & Cost Prompt

```
This infra costs [amount]/month or hits limits at [X]:

[PASTE current resources/usage]

Analyze:
1. Right-sizing opportunities (over-provisioned by observed utilization — show the metric to check)
2. Reserved/committed-use or spot savings where safe
3. Architecture changes with payback period (caching, tiering, batch windows)
4. Alert thresholds to prevent surprise growth
5. What NOT to cut (reliability-critical headroom)

Output: action | monthly savings estimate | risk | verification metric.
Savings are estimates until validated against the billing console — label them.
```

---

# 8. Safety Rules

- Production commands from AI are suggestions: human executes, with blast-radius stated first.
- No CVE assertions from memory — cite the scanner command.
- Incident comms drafted by AI are reviewed by IC before posting.
- "Need more data" with the exact collection command beats a confident wrong cause.

---

# 9. Quality Checklist

- [ ] CI triage ends with fix + prevention, not just cause
- [ ] Infra advice includes exact commands
- [ ] Incident summaries are blameless + verified-labeled
- [ ] Runbook steps are executable without interpretation
- [ ] Cost savings labeled estimates until billing-validated

---

END OF DOCUMENT
