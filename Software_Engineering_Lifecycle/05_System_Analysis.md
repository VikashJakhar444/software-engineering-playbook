# Chapter 05 — System Analysis

Version: 1.0
Status: Official
Phase: 2 — Software Engineering Lifecycle
Authority: Mandatory

---

## Objective

Analyze the system from functional, operational, and behavioral perspectives before solution design and architecture begin.

This chapter defines how the system behaves, interacts, and responds to users, data, and external systems.

It does NOT define implementation.

---

## Inputs

- 01_Project_Ideation.md
- 02_Project_Validation.md
- 03_Project_Scope_&_Boundaries.md
- 04_Requirements_Engineering.md

---

## Outputs

- System Understanding
- Use Case Inventory
- Business Rules
- Data Flow Analysis
- Operational Scenarios
- Edge Case Inventory

---

## Dependencies

Chapters 01–04

---

## Owner

Business Analyst / System Analyst / Technical Lead

---

## Review Frequency

Before Solution Design.

Whenever requirements change.

---

# 1. System Context [M]

System Purpose

External Environment

Primary Interfaces

High-Level Context

---

# 2. Actors [M]

Internal Actors

External Actors

System Services

Background Processes

---

# 3. User Journeys [M]

Journey for every actor.

---

# 4. System Events [M]

User Events

System Events

Scheduled Events

External Events

---

# 5. Use Cases [M]

For every use case define:

Use Case ID

Trigger

Preconditions

Main Flow

Alternate Flow

Exception Flow

Expected Result

Related Requirement IDs

---

# 6. Business Rules [M]

Validation Rules

Processing Rules

Access Rules

Approval Rules

Calculation Rules

---

# 7. Inputs [M]

Source

Format

Validation

Frequency

Sensitivity

---

# 8. Outputs [M]

Consumer

Purpose

Format

Destination

Sensitivity

---

# 9. Data Flow [M]

Data Entry

Processing

Storage

Transfer

Output

Deletion

---

# 10. State Analysis [R]

Possible system states.

Valid state transitions.

---

# 11. Operational Scenarios [R]

Normal Operation

Offline

High Load

Maintenance

Failure Scenarios

Recovery Scenarios

---

# 12. External Interactions [R]

APIs

Operating System

Hardware

Cloud

Network

Third-party Services

---

# 13. Data Ownership [M]

Owner

Custodian

Visibility

Lifecycle

---

# 14. Assumptions [M]

Validated assumptions.

---

# 15. Constraints [M]

Operational limitations.

---

# 16. Edge Cases [M]

Known edge cases.

---

# 17. Analysis Risks [R]

Risk

Impact

Mitigation

---

# 18. Open Questions [M]

Pending analysis questions.

---

# 19. Traceability [M]

Map:

Use Cases

↓

Requirements

↓

Business Rules

↓

Future Modules

---

# 20. Validation Checklist [M]

All actors identified

All journeys documented

All events analyzed

All use cases completed

Business rules documented

Inputs documented

Outputs documented

Data flow understood

State analysis completed

Edge cases recorded

---

# 21. Approval [M]

Status

Approved

Revision Required

Rejected

Approved By

Approval Date

Remarks

---

# 22. Handoff

Next Chapter:

06_Solution_Design.md

Outputs Produced:

Use Case Inventory

Business Rules

Operational Scenarios

Data Flow Analysis
---
END OF DOCUMENT
