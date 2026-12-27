# MESSAGING & QUEUE PATTERNS

Version: 1.0
Status: Official
Phase: 9 — Patterns Library
Authority: Mandatory

---

# Purpose

Patterns for message delivery: FIFO, dead-letter queues, poison messages, priority, fan-out, competing consumers, and delivery-semantics reality.

---

# 1. Delivery Semantics (Know What You Bought)

| Semantic | Guarantee | Cost | Reality |
|---|---|---|---|
| At-most-once | No duplicates; may lose messages | Cheap | Fire-and-forget; fine for metrics/telemetry |
| At-least-once | No loss; duplicates possible | Moderate | Default choice; requires idempotent consumers |
| Exactly-once | No loss, no duplicates | Expensive | Achieved via dedup/idempotency layers — rarely a transport feature |

**Rule: at-least-once + idempotent consumer is the industry-standard sweet spot.** Design the dedup before the first message flows.

---

# 2. FIFO (Ordering)

- True global FIFO is expensive and rarely needed.
- **Per-key FIFO** (partition by entity) is the practical default: order guaranteed within a key, not across keys.
- FIFO queues with strict ordering limit throughput (head-of-line blocking: one slow message delays all behind it) — know your queue's ordered-mode performance cost.
- When order isn't actually required, don't pay for it; unordered consumers scale better.

---

# 3. Dead-Letter Queue (DLQ)

**Problem:** A message that repeatedly fails blocks the queue or burns retries forever.

**Solution:**

- After N attempts (default3–5) with backoff, move the message to a DLQ with the failure reason attached.
- DLQ has its OWN alerting — a growing DLQ is a production issue, not a junk drawer.
- DLQ messages are inspected via a triage runbook: fix consumer (code) vs fix message (poison) vs fix producer (bad contract).
- Reprocessing: after the fix, replay DLQ entries (with dedup safety) — measure time-to-drain.

**Never:** discard silently, or leave DLQ unmonitored (that's data loss with extra steps).

---

# 4. Poison Message

A message that crashes the consumer or can never succeed (malformed payload, missing referenced entity).

Defenses:

- Validate schema at consume entry — reject to DLQ immediately (don't crash).
- Per-message processing time limit — one message cannot hold a worker indefinitely.
- Circuit pattern: if one message type causes failures, pause that partition/topic, alert, fix.
- Crash-loop protection: consumer that restarts N times on the same message → stop and page (orchestrator or supervisor logic).

**Rule:** the consumer must never crash-loop indefinitely — supervisor + alert at3 restarts.

---

# 5. Priority Queues

- Use ONLY when priorities are real and stable (customer-tier support tickets: yes; "everything is P0": no).
- Implementation options: separate queues per priority with weighted consumer allocation, or broker-native priority (know its limits — many brokers starve low-priority lanes under sustained high-priority load).
- **Fairness > raw priority for multi-tenant:** per-tenant round-robin or weighted fair queueing prevents one tenant's flood from starving others.
- Monitor per-priority latency — starvation shows as growing low-priority lag while high-priority looks healthy.

---

# 6. Fan-Out

One event, many independent consumers:

- **Topic broadcast** — each subscriber group gets its own copy (Kafka consumer groups, SNS-class).
- **Per-consumer offset tracking** — a slow consumer doesn't block others (at the cost of each group processing independently).
- **Fan-out amplification risk** — one message triggering heavy work in M consumers multiplies load: keep consumers light or push heavy work back to queues.
- New consumer deployment: decide from-offset vs latest-offset carefully — replaying a year of events into a new consumer is an incident waiting to happen (cap backfill, batch it).

---

# 7. Competing Consumers

Multiple workers consuming one queue for throughput:

- Scale consumers horizontally; each message delivered once across the group.
- **Poison-partition problem** (ordered streams): one stuck key blocks its partition — handle per-message, or reassign partitions on failure.
- **Visibility timeout / lease renewal** — message in-flight isn't lost if a worker dies: lease expires, redelivery happens. Long leases = slow recovery; short leases = redelivery during long processing. Tune to actual processing time, and use heartbeats for long jobs.
- **Graceful shutdown** — on SIGTERM, finish in-flight message (within drain timeout) before exit; never process-kill mid-transaction without idempotent redelivery.

---

# 8. Message Design Rules

- Envelope: id, type, version, source, timestamp, correlation_id, causation_id, tenant_id, trace context.
- Payload: domain facts, minimal — not full database rows (schema coupling) and not secrets.
- Size: keep small; large payloads → object storage reference (the message carries the pointer + checksum).
- Retention: topic-level retention policy (e.g.,7 days default; longer for audit topics with archival).
- Idempotency key: business key (order_id + event type) — consumers dedup on it.

---

# 9. Monitoring (Non-Negotiable)

Per queue/topic/consumer-group:

- **Lag** (messages behind) — the primary health metric; alert on growth rate, not just absolute.
- **Age of oldest unprocessed message** — catches "few messages but stuck for hours."
- DLQ depth + entry rate.
- Processing rate vs produce rate (divergence = trouble).
- Redelivery rate (spikes = consumer bugs or lease misconfig).

---

# 10. Verification

- Duplicate injection test: publish the same message5× → consumer end-state identical to1×.
- Consumer kill test: SIGKILL mid-processing → redelivery → correct final state.
- DLQ drill: inject poison → lands in DLQ with reason → alert fires → replay after fix drains cleanly.
- Backlog drill: stop consumers for10 minutes → lag alert → recovery drains within target time.

---

END OF DOCUMENT
