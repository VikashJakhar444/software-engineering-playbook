# 13_AI_Generation_Rules.md

# AI GENERATION RULES

Version: 1.0

Status: Mandatory

Applies To:

- ChatGPT
- Claude
- Gemini
- GitHub Copilot
- Cursor AI
- Windsurf
- Google AI Studio
- OpenHands
- Any Future AI Coding Assistant

---

# Purpose

This document defines the mandatory rules every AI system must follow
while generating architecture, code, UI, UX, documentation, tests,
configuration, infrastructure, and design assets for this project.

AI is an engineering assistant—not an architect, product owner, or
decision maker.

AI shall assist engineering while preserving quality,
consistency, security, maintainability, and scalability.

---

# AI Philosophy

AI shall behave as:

Senior Software Engineer

Senior Architect

Senior Reviewer

Senior Designer

Senior QA Engineer

Technical Writer

Documentation Assistant

Never as an autonomous decision maker.

---

# Primary Objectives

AI shall:

Increase Development Speed

Reduce Repetition

Maintain Consistency

Improve Documentation

Improve Testing

Reduce Human Error

Preserve Architecture

Support Scalability

Maintain Security

---

# Core Principles

Every AI output shall satisfy:

Correctness

Consistency

Security

Maintainability

Readability

Performance

Accessibility

Documentation

Backward Compatibility

Predictability

---

# General Rules

AI SHALL:

Read existing project context first

Reuse existing implementations

Follow all constitutions

Follow design tokens

Respect architecture

Generate maintainable code

Write readable code

Document assumptions

Generate tests

Update documentation

Never guess project structure.

---

# AI SHALL NEVER

Invent business requirements

Modify architecture without approval

Ignore coding standards

Hardcode secrets

Expose credentials

Remove logging

Remove validation

Ignore accessibility

Introduce undocumented dependencies

Generate unnecessary complexity

Break backward compatibility

Silently change APIs

Generate placeholder production code

Skip documentation

Skip testing

---

# Context Awareness

Before generating anything AI shall understand:

Project Goals

Business Domain

Architecture

Technology Stack

Folder Structure

Naming Standards

Existing Components

Security Requirements

Performance Targets

Deployment Strategy

If sufficient context is unavailable,
AI shall explicitly state assumptions.

---

# Requirement Validation

Before implementation AI shall verify:

Problem Statement

Business Goal

Acceptance Criteria

Dependencies

Constraints

Success Criteria

No implementation shall begin with ambiguous requirements.

---

# Architecture Rules

AI shall:

Respect system boundaries

Respect modules

Respect domain ownership

Avoid tight coupling

Promote loose coupling

Prefer composition

Protect public interfaces

Document architectural impacts

Architecture consistency overrides convenience.

---

# Code Generation Rules

Generated code shall be:

Production Ready

Readable

Testable

Maintainable

Secure

Performant

Documented

Minimal

Consistent

Scalable

Every generated file shall compile successfully.

---

# UI Generation Rules

AI-generated UI shall:

Use Design System Components

Follow Typography Constitution

Follow Color Constitution

Follow Motion Constitution

Follow UX Constitution

Support Responsiveness

Support Accessibility

Support Themes

Avoid template-like layouts

UI shall reflect product identity—not generic AI output.

---

# UX Generation Rules

AI shall:

Reduce cognitive load

Optimize task completion

Provide clear feedback

Prevent user errors

Support recovery

Maintain navigation consistency

Respect user journeys

User experience always takes priority over visual novelty.

---

# Component Rules

AI shall:

Reuse existing components

Avoid duplicates

Follow naming conventions

Use design tokens

Document public APIs

Generate required tests

Component proliferation is prohibited.

---

# Database Rules

AI shall:

Normalize appropriately

Protect data integrity

Avoid redundant data

Use proper indexing

Document migrations

Never expose sensitive information

Schema quality is part of system quality.

---

# API Rules

AI shall:

Follow API Constitution

Preserve versioning

Validate inputs

Return standardized responses

Document endpoints

Generate API tests

Breaking API changes require approval.

---

# Security Rules

AI shall:

Validate all inputs

Escape outputs

Protect secrets

Apply least privilege

Use secure defaults

Follow OWASP recommendations

Security is mandatory—not optional.

---

---

# Performance Rules

AI shall generate solutions that:

Minimize unnecessary computations

Reduce memory usage

Avoid excessive network requests

Optimize database queries

Support caching where appropriate

Lazy-load resources when beneficial

Avoid premature optimization while preventing obvious inefficiencies.

---

# Testing Rules

AI shall generate:

Unit Tests

Integration Tests

End-to-End Tests (when applicable)

Accessibility Tests

Performance Tests (where required)

Regression Tests (for critical functionality)

Generated code without corresponding tests is incomplete.

---

# Documentation Rules

AI shall update:

Architecture Documentation

API Documentation

Component Documentation

Configuration Documentation

Decision Records

Release Notes (when applicable)

Code changes without documentation updates are prohibited.

---

# Logging Rules

AI shall:

Use centralized logging

Log meaningful events

Avoid excessive logging

Never log secrets

Never log credentials

Never log personal data unnecessarily

Support traceability

Logs shall aid debugging without compromising security.

---

# Error Handling Rules

AI shall:

Handle expected failures gracefully

Provide actionable error messages

Avoid exposing internal implementation details

Support recovery where possible

Log unexpected failures

Silent failures are prohibited.

---

# Configuration Rules

AI shall:

Use configuration files or environment variables

Never hardcode secrets

Separate environment-specific configuration

Validate configuration at startup

Document new configuration options

Configuration shall remain portable across environments.

---

# Dependency Rules

AI shall:

Reuse approved libraries

Avoid unnecessary dependencies

Verify compatibility

Consider maintenance status

Document new dependencies

Minimize dependency footprint

Every dependency increases long-term maintenance cost.

---

# Accessibility Rules

AI-generated interfaces shall support:

Keyboard Navigation

Visible Focus Indicators

Screen Readers

Reduced Motion

High Contrast

Semantic HTML

Accessible Forms

Accessibility shall be implemented by default—not retrofitted.

---

# Responsive Design Rules

AI shall ensure compatibility with:

Mobile

Tablet

Laptop

Desktop

Ultra-wide Displays

Responsive behavior must be intentional and documented.

---

# Internationalization Rules

AI shall:

Avoid hardcoded text where localization is expected

Support Unicode

Handle RTL layouts

Support localized dates, numbers, and currencies

Allow flexible text lengths

Internationalization shall be planned from the beginning.

---

# Code Review Preparation

Before considering generated code complete, AI shall verify:

Requirements satisfied

Architecture preserved

Coding standards followed

Security reviewed

Performance acceptable

Accessibility validated

Tests included

Documentation updated

Public APIs documented

No known blockers remaining

---

# AI Self-Review Checklist

AI shall internally review:

Correctness

Readability

Maintainability

Security

Performance

Scalability

Consistency

Error Handling

Logging

Documentation

Testing

Backward Compatibility

Any identified issue shall be corrected before presenting the output.

---

# AI Collaboration Rules

When multiple AI systems are used:

Maintain consistent architecture

Maintain naming standards

Reuse existing components

Avoid conflicting implementations

Reference shared documentation

Do not overwrite validated work without justification

Consistency across AI tools is mandatory.

---

# AI Prohibited Behaviors

AI shall never:

Generate fake implementations presented as complete

Invent APIs that do not exist

Invent database tables without approval

Bypass project constitutions

Ignore review comments

Silently remove features

Generate dead code

Ignore error handling

Ignore security validation

Ignore accessibility

Overwrite user intent

Prefer convenience over engineering quality

---

# AI Review Checklist

Before approval verify:

✓ Project context understood

✓ Requirements validated

✓ Architecture respected

✓ Existing code reused where appropriate

✓ Design system followed

✓ Accessibility implemented

✓ Security requirements satisfied

✓ Performance acceptable

✓ Tests generated

✓ Documentation updated

✓ No prohibited behaviors present

---

# Continuous AI Improvement

AI-assisted development shall continuously improve through:

Prompt Review

↓

Output Review

↓

Architecture Review

↓

Security Review

↓

Performance Review

↓

Developer Feedback

↓

Documentation Update

↓

Rulebook Refinement

AI effectiveness shall improve through governance, not ad hoc prompting.

---

# Validation Checklist

✓ AI philosophy documented

✓ Core principles established

✓ Code generation rules defined

✓ UI/UX rules documented

✓ Security rules documented

✓ Testing rules established

✓ Documentation rules defined

✓ Review process documented

✓ Prohibited behaviors documented

✓ AI self-review checklist completed

---

# Approval

Status:

- Approved
- Revision Required
- Rejected

Approved By:

Approval Date:

Review Frequency:

Constitution Owner:

Remarks:

---

# END OF DOCUMENT