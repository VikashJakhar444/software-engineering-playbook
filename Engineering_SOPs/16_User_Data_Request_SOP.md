# USER DATA REQUEST SOP

Version: 1.0
Status: Official
Phase: 11 — Engineering SOPs
Authority: Mandatory

---

# Purpose

Handle user data rights — access, export, deletion — within legal timelines with verified identity and complete execution across all systems.

---

# Scope

Requests under applicable privacy law (GDPR-class rights: access/rectification/portability/erasure, CCPA-class: know/delete/opt-out) and contractual privacy commitments. Covers end users AND prospects where applicable.

---

# Roles

- **Privacy owner** — single accountable person for the request lifecycle (named; backup exists).
- **Support/intake** — receives requests, verifies identity, communicates with the user.
- **Engineering** — executes technical retrieval/deletion across systems.
- **Legal** — handles edge cases (legal hold conflicts, regulator inquiries).

---

# Prerequisites

- [ ] Data map current: every store holding user data (DBs, logs, analytics, backups, caches, email tools, exports, SaaS processors) with owner — deletion completeness depends on this map
- [ ] Intake channel published in privacy policy (email/form)
- [ ] Identity verification standard (Section2)
- [ ] Request tracking system with SLA clocks (created → verified → executed → confirmed)
- [ ] Templates: acknowledgment, verification request, completion confirmation

---

# Procedure

## 1. Intake (Day0)

- Log request: user identifier, type (access/export/deletion/other), date received (SLA clock starts — receipt, not verification).
- Acknowledge within72 hours (or sooner per law): what we received, what happens next, expected timeline.

## 2. Identity Verification (Before ANY data moves)

- Verify requester is the data subject (or authorized agent): match account email via confirmation link + one additional signal (recent activity detail, account-specific fact) per risk.
- Deletion/access requests: NEVER fulfill based on email alone (account-takeover risk = data breach).
- Agent requests: require written authorization from the subject + agent identity.
- Verification failure after [2 attempts +7 days] → close with notice; fraud attempts logged.

## 3. Access / Export

1. Query the data map — collect from EVERY store (Section map completeness is the work; one missed store = incomplete response).
2. Compile: personal data categories, purposes, recipients, retention, and the actual data (structured export: JSON/CSV — machine-readable for portability).
3. Review for THIRD-PARTY data (other users' messages in threads → redact) and system data (not personal data — exclude).
4. Deliver securely: authenticated download link (short expiry) or encrypted delivery — never unencrypted email attachments of personal data.
5. Log what was delivered, when, to whom (verified).

Timeline: within30 days of verified request (extendable per law with notice — extension communicated BEFORE the deadline, not after).

## 4. Deletion (Erasure)

1. Identify all stores from the data map; determine per-store action: hard delete / anonymize (where legal retention applies) / tombstone.
2. **Legal hold check FIRST:** active litigation, fraud investigation, financial-transaction retention (tax law: transaction records often retained X years), safety issues — legal confirms what must be retained; rest proceeds.
3. Execute across: primary DB, replicas/search indexes, caches, analytics (or documented irreversibly-anonymized state), SaaS processors (their deletion APIs — submit and CONFIRM receipt), email systems, file storage, exports/backups.
4. **Backups:** documented approach — typically: exclude from active systems immediately; backups age out per rotation (state this honestly to the user: "removed from active systems; aged from backups within X days per our cycle").
5. Anonymization alternative (allowed where law permits and purpose is analytics): irreversible re-identification prevention — document the method so audits accept it.
6. Completion confirmation to user: what was deleted/anonymized, what was retained and WHY (legal basis), timeline for backup aging.

Timeline: within30 days of verified request (law-specific variations tracked in the tracking system).

## 5. Rectification / Other

- Correction requests: execute like access (map-driven) — correct primary + notify processors where data was shared.
- Opt-out (sale/share, marketing): apply preference across systems; confirm; ensure marketing tools honor it (test send suppression).

---

# Verification

- Completeness checklist per request: data map stores all touched (or documented why not applicable) — privacy owner signs off before delivery.
- Quarterly: sample audit of completed requests (correct within timeline, right identity checks, full coverage).
- Deletion drill annually: pick a test account → full erasure → verify across ALL map stores (gaps found = data map fix + this SOP fix).
- Tracking report monthly: open requests vs SLA; zero overdue (overdue = legal exposure — escalate immediately when at risk).

---

# Rollback / Escalation

- Request arrives via unusual channel (legal letter, regulator) → route to legal SAME DAY; standard intake pauses for their instructions.
- Data found outside the map during a request → treat as data-map incident: complete the request anyway, fix the map, review why the store was invisible.
- Deletion conflicts with legal hold → legal defines retention scope in writing; user receives accurate partial-deletion confirmation.
- SLA at risk (complex request) → privacy owner notifies user BEFORE deadline with specific reason + new date (proactive extension = compliant; silent miss = violation).
- Suspected fraudulent request → verification fails safe (no data released), security informed if pattern detected.

---

# Related Documents

- Access Request SOP (internal access vs user rights — distinct flows)
- Backup & Restore SOP (backup aging reality), Third-Party Outage (processor deletion APIs)
- Compliance & Legal (Lifecycle §24), Data Dictionary Template (PII inventory)

---

END OF DOCUMENT
