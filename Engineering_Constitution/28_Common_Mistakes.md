# 28_Common_Mistakes.md

# COMMON MISTAKES

Version: 1.0

Status: Mandatory Reference

Applies To:

- Software Engineers
- Architects
- Designers
- QA Engineers
- DevOps Engineers
- Product Managers
- AI Coding Assistants

---

# Purpose

This document catalogs the most common engineering, design,
architecture, product, security, and AI-related mistakes that lead
to poor software quality.

Its objective is prevention rather than correction.

Every engineer and AI assistant shall consult this document before
starting any major implementation.

---

# Engineering Philosophy

Most software failures are not caused by difficult problems.

They are caused by repeated simple mistakes.

Preventing common mistakes is significantly cheaper than fixing them later.

---

# Section 1 — Product Mistakes

❌ Building before validating the idea

❌ Solving a problem nobody has

❌ Ignoring user research

❌ Copying competitors blindly

❌ Feature bloat

❌ Undefined success metrics

❌ No product vision

❌ Poor prioritization

❌ Ignoring feedback

❌ Designing for yourself instead of users

Correct Practice:

Validate → Prioritize → Build → Measure → Improve

---

# Section 2 — Architecture Mistakes

❌ Tight coupling

❌ Circular dependencies

❌ God Objects

❌ Monolithic business logic

❌ Mixing UI with business logic

❌ Ignoring scalability

❌ No separation of concerns

❌ Hidden dependencies

❌ Architecture drift

Correct Practice:

Small modules

Clear boundaries

Loose coupling

High cohesion

---

# Section 3 — Backend Mistakes

❌ Business logic inside controllers

❌ Hardcoded configuration

❌ Missing validation

❌ Poor error handling

❌ Duplicate logic

❌ Blocking operations

❌ No logging

❌ No monitoring

❌ Ignoring asynchronous processing

Correct Practice:

Thin controllers

Service layer

Reusable logic

Validated inputs

Structured logging

---

# Section 4 — Frontend Mistakes

❌ Random spacing

❌ Random colors

❌ Random typography

❌ Generic AI templates

❌ Huge components

❌ Inline styles everywhere

❌ No loading state

❌ No empty state

❌ Poor responsive layouts

❌ Inconsistent UI

Correct Practice:

Design System

Reusable Components

Responsive Layouts

Meaningful States

Consistent Visual Language

---

# Section 5 — UI Design Mistakes

❌ Too many colors

❌ Too many fonts

❌ Poor hierarchy

❌ Weak CTA

❌ Visual clutter

❌ No whitespace

❌ Inconsistent icons

❌ Overdesigned interfaces

Correct Practice:

Visual hierarchy

Minimalism

Consistency

Whitespace

Brand identity

---

# Section 6 — UX Mistakes

❌ Confusing navigation

❌ Long user flows

❌ Unexpected interactions

❌ Poor feedback

❌ Hidden actions

❌ Weak onboarding

❌ Ignoring accessibility

Correct Practice:

Predictable

Simple

Fast

Accessible

User-centered

---

# Section 7 — Database Mistakes

❌ Missing indexes

❌ Duplicate data

❌ Poor naming

❌ Unsafe migrations

❌ Large transactions

❌ Missing constraints

❌ Ignoring normalization

Correct Practice:

Normalized schema

Indexes

Safe migrations

Clear relationships

---

# Section 8 — API Mistakes

❌ Breaking existing API contracts

❌ Inconsistent endpoint naming

❌ Returning inconsistent response formats

❌ Missing authentication

❌ Missing authorization

❌ Poor error messages

❌ No versioning

❌ Missing rate limiting

❌ No API documentation

Correct Practice:

Stable contracts

Consistent responses

Version APIs

Document everything

Secure every endpoint

---

# Section 9 — Security Mistakes

❌ Hardcoded secrets

❌ SQL Injection vulnerabilities

❌ XSS vulnerabilities

❌ CSRF vulnerabilities

❌ Missing HTTPS

❌ Weak password policies

❌ Excessive permissions

❌ Missing audit logs

❌ Outdated dependencies

Correct Practice:

Least privilege

Secure defaults

Continuous scanning

Encrypted secrets

Defense in depth

---

# Section 10 — Performance Mistakes

❌ N+1 database queries

❌ Large bundle sizes

❌ Blocking I/O

❌ Memory leaks

❌ Unoptimized images

❌ Excessive re-rendering

❌ Missing caching

❌ Inefficient algorithms

Correct Practice:

Profile first

Cache intelligently

Optimize assets

Measure continuously

---

# Section 11 — DevOps Mistakes

❌ Manual production deployments

❌ Infrastructure drift

❌ No rollback plan

❌ Hardcoded environment values

❌ Missing monitoring

❌ No alerting

❌ Shared credentials

❌ Untested disaster recovery

Correct Practice:

CI/CD

Infrastructure as Code

Immutable deployments

Automated monitoring

---

# Section 12 — Documentation Mistakes

❌ Missing README

❌ Outdated diagrams

❌ Undocumented APIs

❌ Missing setup guides

❌ No decision records

❌ Broken links

❌ Knowledge only in team chats

Correct Practice:

Living documentation

Version control

Single source of truth

Regular reviews

---

# Section 13 — AI Development Mistakes

❌ Accepting AI output without review

❌ Blind copy-paste

❌ Ignoring architecture

❌ Allowing duplicate logic

❌ Generic AI UI

❌ Hallucinated APIs

❌ Missing tests

❌ Missing documentation

❌ Trusting generated code blindly

Correct Practice:

AI generates

↓

Human reviews

↓

Architecture validated

↓

Tests written

↓

Documentation updated

↓

Quality gates passed

---

# Section 14 — Team Collaboration Mistakes

❌ No code reviews

❌ Poor communication

❌ Unclear ownership

❌ Large pull requests

❌ Ignoring technical debt

❌ No retrospectives

❌ Inconsistent standards

Correct Practice:

Small reviews

Clear ownership

Frequent communication

Shared standards

Continuous learning

---

# Master Prevention Checklist

Before starting any task verify:

☐ Requirements understood

☐ Existing implementation checked

☐ Architecture reviewed

☐ Security considered

☐ Performance considered

☐ Scalability considered

☐ Documentation planned

☐ Tests planned

☐ AI governance followed

---

# Continuous Learning Process

Every major incident shall produce:

Root Cause Analysis

↓

Engineering Discussion

↓

Documentation Update

↓

Checklist Update

↓

Architecture Improvement

↓

Automation Opportunity

↓

Knowledge Sharing

↓

Prevention Strategy

Mistakes shall become learning assets—not recurring problems.

---

# Validation Checklist

✓ Product mistakes documented

✓ Architecture mistakes documented

✓ Backend mistakes documented

✓ Frontend mistakes documented

✓ Security mistakes documented

✓ AI mistakes documented

✓ Prevention checklist created

✓ Continuous learning process defined

---

# END OF DOCUMENT