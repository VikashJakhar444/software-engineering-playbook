# 30_Golden_Rules.md

# GOLDEN RULES

Version: 1.0

Status: ABSOLUTE (NON-NEGOTIABLE)

Priority: Highest

Applies To:

- Every Engineer
- Every Designer
- Every Architect
- Every Product Manager
- Every QA Engineer
- Every DevOps Engineer
- Every AI Assistant
- Every Future Contributor

---

# Purpose

This document contains the highest-level engineering laws that override
all other implementation preferences.

If two rules conflict, these Golden Rules take precedence unless a
documented Architecture Decision Record (ADR) explicitly approves an
exception.

These are not recommendations.

These are laws.

---

# Engineering Philosophy

Software lasts far longer than the code written today.

Every decision shall optimize for:

Long-Term Maintainability

Correctness

Scalability

Reliability

Security

Developer Experience

User Experience

Business Value

---

# Golden Rule 1

Build the right product before building the product right.

Never implement features before validating the actual problem.

---

# Golden Rule 2

Requirements are the source of truth.

Never implement undocumented assumptions.

Clarify uncertainty before writing code.

---

# Golden Rule 3

Architecture comes before implementation.

Good code cannot compensate for poor architecture.

---

# Golden Rule 4

Optimize for maintainability before cleverness.

Future engineers must understand the system without requiring the
original author.

Readable code always wins.

---

# Golden Rule 5

Never duplicate knowledge.

If logic exists once, reuse it.

Duplication creates inconsistent systems.

---

# Golden Rule 6

Every module shall have a single responsibility.

Small focused modules outlive large intelligent modules.

---

# Golden Rule 7

Every dependency introduces long-term cost.

Adopt a dependency only after evaluating:

Business value

Maintenance

Security

Performance

Community support

Licensing

---

# Golden Rule 8

Security is mandatory.

Never trade security for convenience.

Temporary security shortcuts become permanent vulnerabilities.

---

# Golden Rule 9

Performance is a feature.

Slow software is broken software.

Measure performance continuously.

---

# Golden Rule 10

Scalability begins on day one.

Never assume the current scale will remain the maximum scale.

---

# Golden Rule 11

Every feature shall be testable.

If software cannot be tested, it cannot be trusted.

---

# Golden Rule 12

Automation beats manual repetition.

If a task is repeated, automate it.

---

# Golden Rule 13

Documentation is part of development.

Undocumented software is incomplete software.

---

# Golden Rule 14

Observability is mandatory.

If a system cannot explain what it is doing, it cannot be operated
reliably.

---

# Golden Rule 15

Every failure shall produce learning.

Every incident shall improve:

Documentation

Automation

Architecture

Testing

Monitoring

Processes

Never repeat preventable mistakes.

---

# Golden Rule 16

Design for change.

Requirements, technologies, users, and businesses evolve.

Architect systems that can evolve without complete rewrites.

---

# Golden Rule 17

Prefer simplicity over complexity.

Simple systems are:

Easier to understand

Easier to test

Easier to secure

Easier to scale

Easier to maintain

Complexity shall always require clear engineering justification.

---

# Golden Rule 18

Measure everything that matters.

Collect metrics for:

Performance

Reliability

Security

Availability

Business Outcomes

Engineering Productivity

Data shall guide engineering decisions.

---

# Golden Rule 19

Protect production at all costs.

Production systems are the organization's most valuable engineering assets.

No unreviewed change shall reach production.

No manual hotfix shall bypass governance except during declared emergency procedures.

---

# Golden Rule 20

Respect backward compatibility.

Breaking existing users is the last option—not the first.

When breaking changes are unavoidable:

Document them

Version them

Communicate them

Provide migration paths

---

# Golden Rule 21

Every decision shall be reversible where practical.

Avoid irreversible architecture, infrastructure, database, or deployment decisions.

Reversible decisions accelerate innovation.

---

# Golden Rule 22

The user experience is the final quality metric.

Internal technical excellence is valuable only when it results in a better experience for users.

Every engineering decision shall ultimately improve user value.

---

# Golden Rule 23

AI is an assistant—not an authority.

AI may:

Generate ideas

Generate code

Generate documentation

Suggest improvements

AI shall NEVER:

Replace engineering judgment

Replace architecture reviews

Replace security reviews

Replace human accountability

Every AI-generated artifact requires human validation.

---

# Golden Rule 24

Quality is everyone's responsibility.

Quality belongs to:

Product

Engineering

Design

QA

Security

DevOps

Management

No team may delegate quality entirely to another team.

---

# Golden Rule 25

Leave the system better than you found it.

Every contribution should improve at least one of:

Code

Documentation

Tests

Architecture

Performance

Security

Developer Experience

Small continuous improvements compound into engineering excellence.

---

# Master Engineering Oath

Every contributor shall strive to build software that is:

Correct before clever.

Simple before complex.

Secure before convenient.

Reliable before fast.

Maintainable before optimized.

Observable before deployed.

Documented before forgotten.

Tested before trusted.

Scalable before necessary.

Useful before impressive.

These principles define the engineering culture of the project.

---

# Final Validation Checklist

Before considering any feature complete, verify:

✓ Problem validated

✓ Requirements approved

✓ Architecture respected

✓ Code reviewed

✓ Security verified

✓ Performance measured

✓ Scalability considered

✓ Tests passed

✓ Documentation updated

✓ Monitoring configured

✓ Deployment validated

✓ AI output reviewed

✓ Stakeholder approval received

---

# Constitutional Hierarchy

Engineering governance shall follow this order of precedence:

1. Golden Rules

↓

2. Master Directives

↓

3. Constitutions

↓

4. Quality Gates

↓

5. Review Checklists

↓

6. Project Standards

↓

7. Team Conventions

↓

8. Individual Preferences

Higher-priority documents always override lower-priority guidance.

---

# Closing Statement

Engineering excellence is not achieved by writing more code.

It is achieved by making disciplined, repeatable, evidence-based decisions throughout the entire software lifecycle.

Every contributor—human or AI—shall uphold these Golden Rules to ensure that the system remains secure, maintainable, scalable, reliable, and valuable for years to come.

---

# END OF DOCUMENT