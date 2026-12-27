# DATA DICTIONARY TEMPLATE

Version: 1.0
Status: Official
Phase: 10 — Project Templates
Authority: Mandatory

---

# 1. Document Control

| Field | Value |
|---|---|
| System / Data store | <name, e.g., Orders DB (Postgres)> |
| Version | 1.0 |
| Status | Draft / Active |
| Data owner (accountable) | <name / role> |
| Steward (maintains this doc) | <name / role> |
| Last updated | <YYYY-MM-DD> |
| Review cadence | Quarterly, or after any schema change |
| Source of truth | Database migrations in `<repo path>` — this document describes them |

*A data dictionary is only trustworthy if it changes with the schema. Schema migrations must include a dictionary update in the same pull request.*

---

# 2. Store Overview

| Field | Value |
|---|---|
| Engine and version | <e.g., PostgreSQL 16> |
| Location / residency | <region / cloud / on-prem> |
| Classification | Public / Internal / Confidential / Regulated |
| Encryption at rest | <mechanism> |
| Backup policy | <link to Backup SOP, RPO/RTO> |
| Retention default | <period> |
| Consumers | <teams / services reading this data> |
| PII present? | Yes / No — <which tables> |

---

# 3. Table / Entity Definitions

| Table | Purpose | Rows (approx.) | Owner | PII? | Retention | Sensitivity |
|---|---|---|---|---|---|---|
| `orders` | <what it stores and why> | <N> | <name> | Yes | <period> | Confidential |
| `order_items` | | | | Yes (indirect) | | |
| `audit_log` | | | | Yes (actor IDs) | <period> | Internal |
| `feature_flags` | | | No | Indefinite | Internal |

---

# 4. Field Definitions

*One section per table. Include every column. Never leave a meaning cell blank — "unknown" is an acceptable value with a ticket attached; empty is not.*

## 4.1 Table: `orders`

| Column | Type | Nullable | Default | Meaning | Allowed values / range | PII | Owner |
|---|---|---|---|---|---|---|---|
| `id` | uuid | No | `gen_random_uuid()` | Primary key | v4 UUID | No | <name> |
| `customer_id` | uuid | No | — | FK to `customers.id` | valid UUID | Yes (link) | <name> |
| `status` | varchar(20) | No | `pending` | Lifecycle state of the order | `pending`, `paid`, `shipped`, `cancelled`, `refunded` | No | <name> |
| `total_cents` | bigint | No | `0` | Order total in minor currency units | 0 – 9223372036854775807 | No | <name> |
| `currency` | char(3) | No | `USD` | ISO 4217 currency code | 3-letter ISO code | No | <name> |
| `placed_at` | timestamptz | No | `now()` | When the order was created | UTC timestamps | No | <name> |
| `updated_at` | timestamptz | No | `now()` | Last modification time | UTC timestamps | No | <name> |
| `shipping_address_id` | uuid | Yes | `NULL` | FK to address; NULL for digital goods | valid UUID or NULL | Yes (link) | <name> |

**Indexes:** `orders (customer_id)`, `orders (status, placed_at)`, unique `orders (id)`.
**Constraints:** `total_cents >= 0`; `status` in allowed set.
**Retention / deletion:** rows retained <N> years for financial compliance; deletion follows `User_Data_Request_SOP.md`.

## 4.2 Table: `<next table>`

| Column | Type | Nullable | Default | Meaning | Allowed values / range | PII | Owner |
|---|---|---|---|---|---|---|---|
| | | | | | | | |

---

# 5. Reference / Enumerated Values

| Domain | Value | Meaning | Active? |
|---|---|---|---|
| `order_status` | `pending` | Created, not yet paid | Yes |
| `order_status` | `paid` | Payment captured | Yes |
| `order_status` | `legacy_hold` | Pre-2024 state, no longer set | No — retired |

*Retired values stay documented so historical rows remain interpretable.*

---

# 6. Relationships and Integrity

| From | To | Cardinality | On delete | Enforced by |
|---|---|---|---|---|
| `orders.customer_id` | `customers.id` | Many-to-one | Restrict | FK constraint |
| `order_items.order_id` | `orders.id` | Many-to-one | Cascade | FK constraint |

---

# 7. PII and Sensitivity Register

| Field (table.column) | PII category | Lawful basis / purpose | Access restricted to | Masking in non-prod | Retention |
|---|---|---|---|---|---|
| `customers.email` | Contact | Contract performance | Support, billing roles | Yes — masked | <period> |
| `orders.shipping_address_id` → address | Address | Contract performance | Support, logistics | Yes | <period> |

*Every field flagged PII here must appear in the access control inventory and in the deletion/export procedure of `User_Data_Request_SOP.md`.*

---

# 8. Change Log

| Date | Table | Change (added / modified / retired) | Migration ID | Author | Approved by |
|---|---|---|---|---|---|
| <YYYY-MM-DD> | `orders` | Added `shipping_address_id` | `<migration>` | <name> | <name> |

---

# 9. Maintenance Procedure

1. Every schema migration PR includes the corresponding dictionary row changes in the same PR.
2. The data steward reviews the diff before merge.
3. Quarterly, the steward samples 10 random columns and verifies meaning and PII flags against reality; discrepancies become tickets.
4. When a service loses ownership, the engineering manager reassigns the owner within 5 working days.
5. Retired tables are marked `Status: Retired` with a retirement date — never deleted from this document while any data remains.

---

# 10. Self-Check

- [ ] Every table and column documented, including defaults and allowed values.
- [ ] No empty meaning cells.
- [ ] PII register covers all fields flagged PII in the field tables.
- [ ] Retention stated for every table containing user data.
- [ ] Owners named for every table.
- [ ] Change log current.

---
END OF DOCUMENT
