# 09_Animation_&_Motion_Constitution.md

# ANIMATION & MOTION CONSTITUTION

Version: 1.0

Status: Mandatory

Applies To:

- Motion Designers
- UI Designers
- UX Designers
- Frontend Engineers
- Creative Engineers
- AI Coding Assistants

---

# Purpose

This constitution defines how animation and motion shall be designed,
implemented, optimized, reviewed, and maintained throughout the project.

Motion is a communication system.

It exists to improve usability,
guide attention,
provide feedback,
reinforce hierarchy,
and increase perceived quality.

Motion must never exist purely for decoration.

---

# Motion Philosophy

Every animation shall be:

Purposeful

Predictable

Natural

Responsive

Accessible

Performant

Consistent

Subtle

Scalable

Motion should help users think less.

---

# Primary Objectives

Motion shall:

Guide Attention

Show Relationships

Explain Transitions

Improve Navigation

Provide Feedback

Reduce Confusion

Increase Delight

Improve Perceived Performance

Strengthen Brand Identity

---

# Core Principles

Every animation shall satisfy:

Purpose

Consistency

Timing

Performance

Accessibility

Recoverability

Responsiveness

Predictability

No animation should surprise users unnecessarily.

---

# Motion Categories

Define animations for:

Page Transitions

Navigation

Buttons

Forms

Cards

Lists

Tables

Dialogs

Modals

Tooltips

Notifications

Loaders

Skeleton Screens

Progress Indicators

Charts

Data Visualization

Empty States

Errors

Success States

Hover States

Focus States

Drag & Drop

Gesture Interactions

Microinteractions

---

# Motion Hierarchy

Priority Levels:

Critical Motion

↓

Primary Motion

↓

Secondary Motion

↓

Decorative Motion

Decorative motion must never compete with functional motion.

---

# Motion Goals

Every animation shall answer:

Why does it exist?

What information does it communicate?

Does it improve usability?

Can it be simplified?

Does it improve accessibility?

---

# Motion Timing

Animations shall define:

Delay

Duration

Easing

Iteration

Completion Behavior

Interruptibility

Timing must remain consistent throughout the product.

---

# Duration Guidelines

Micro Interaction:

75–150 ms

Small Transition:

150–250 ms

Standard Transition:

250–350 ms

Large Transition:

350–500 ms

Complex Transition:

500–700 ms

Anything exceeding 700 ms requires explicit approval.

---

# Easing Rules

Use consistent easing tokens.

Examples:

Ease In

Ease Out

Ease In-Out

Linear

Spring

Bounce (Rare)

Elastic (Exceptional)

Random easing is prohibited.

---

# Motion Direction

Movement should communicate meaning.

Examples:

Forward → Next

Backward → Previous

Up → Reveal

Down → Collapse

Scale → Focus

Fade → Context Change

Direction must remain consistent.

---

# Transition Rules

Transitions must communicate:

Navigation

State Changes

Hierarchy

Relationships

Loading

Completion

Every transition should preserve user context.

---

# Microinteractions

Microinteractions shall provide feedback for:

Clicks

Hover

Focus

Typing

Selection

Validation

Loading

Completion

Errors

Microinteractions should be subtle and immediate.

---

# Loading Motion

Loading animations shall:

Reduce perceived waiting

Provide reassurance

Show progress

Prevent blank screens

Preferred patterns:

Skeleton Loading

Progress Bars

Circular Indicators

Shimmer Effects

Blank loading screens are prohibited.

---

# Feedback Motion

Motion shall communicate:

Success

Warning

Error

Information

Progress

Completion

Cancelled Actions

Feedback must be immediate and understandable.

---

# Navigation Motion

Navigation shall use motion to:

Maintain orientation

Preserve context

Reduce disorientation

Show screen relationships

Navigation animations should never delay productivity.

---

# Gesture Motion

Supported gestures shall define:

Tap

Double Tap

Long Press

Swipe

Drag

Drop

Pinch

Zoom

Rotate

Gesture feedback shall be immediate.

---

# Scroll Behavior

Scrolling shall remain:

Smooth

Predictable

Stable

Responsive

Avoid:

Scroll Jank

Unexpected Jumps

Layout Shift

Blocking Scroll

---

# Layout Stability

Animations must never create:

Unexpected Layout Shift

Text Movement

Button Relocation

Content Jumping

Visual Instability

Stable layouts improve trust.

---

# Motion Accessibility

Every animation shall support:

Reduced Motion Mode

Keyboard Navigation

Screen Readers

Pause (where appropriate)

Alternative Feedback

Motion must never become a usability barrier.

---

# Reduced Motion Policy

When Reduced Motion is enabled:

Disable decorative animations

Reduce transition distance

Reduce scaling effects

Reduce parallax

Maintain usability feedback

Accessibility preferences override design preferences.

---

---

# Animation Performance

Every animation shall be optimized for performance.

Optimize:

Frame Rate

GPU Utilization

CPU Usage

Memory Consumption

Rendering Pipeline

Animation Startup Time

Animation Completion Time

Target:

60 FPS minimum for standard interactions.

Lower frame rates require documented justification.

---

# Hardware Acceleration

Prefer GPU-accelerated properties whenever possible.

Preferred properties:

Transform

Opacity

Avoid animating:

Width

Height

Top

Left

Margin

Padding

Box Shadow (heavy)

Filter (complex)

Layout-triggering properties should be minimized.

---

# Animation Tokens

Every animation shall use predefined design tokens.

Examples:

Duration Tokens

Delay Tokens

Easing Tokens

Scale Tokens

Rotation Tokens

Opacity Tokens

Distance Tokens

Spring Tokens

Hardcoded animation values are prohibited.

---

# Brand Motion Language

Motion shall reinforce brand identity.

Brand motion characteristics shall define:

Energy Level

Smoothness

Personality

Acceleration

Deceleration

Responsiveness

Consistency

Every product must feel like it belongs to the same ecosystem.

---

# Animation Consistency

Animations shall remain consistent across:

Pages

Components

Dialogs

Navigation

Forms

Lists

Cards

Tables

Notifications

Inconsistent motion patterns are prohibited.

---

# Component Motion Rules

Every interactive component shall define animations for:

Appear

Disappear

Hover

Focus

Pressed

Disabled

Loading

Error

Success

Expanded

Collapsed

All supported states must be documented.

---

# Modal & Dialog Motion

Dialogs shall:

Appear naturally

Preserve user context

Avoid abrupt transitions

Support keyboard interaction

Respect reduced motion settings

Closing animations must never delay user actions.

---

# Notification Motion

Notifications shall:

Enter smoothly

Remain noticeable

Avoid blocking workflows

Exit gracefully

Never distract from primary tasks.

---

# Page Transition Rules

Page transitions shall:

Preserve context

Maintain orientation

Feel responsive

Avoid unnecessary delays

Avoid excessive visual effects

Users should immediately understand navigation flow.

---

# Data Visualization Motion

Charts and graphs may animate only to:

Reveal information

Explain changes

Highlight trends

Focus attention

Decorative chart animations are discouraged.

---

# Error & Success Motion

Motion shall reinforce feedback.

Success:

Subtle confirmation

Error:

Immediate attention

Warning:

Gentle emphasis

Critical:

Clear visibility without panic

Animations must match severity.

---

# AI Motion Rules

AI-generated animations SHALL:

Follow motion tokens

Use approved easing curves

Respect duration guidelines

Support reduced motion

Maintain layout stability

Optimize for performance

Reuse existing motion patterns

AI SHALL NEVER:

Invent animation styles

Use excessive motion

Delay workflows

Ignore accessibility

Cause layout shifts

Introduce inconsistent interactions

---

# Motion Review Checklist

Before approval verify:

✓ Motion has a clear purpose

✓ Duration follows standards

✓ Easing tokens used

✓ GPU-friendly properties used

✓ Reduced motion supported

✓ Performance acceptable

✓ Layout stability preserved

✓ Accessibility verified

✓ Brand consistency maintained

✓ Motion documentation updated

---

# Common Motion Anti-Patterns

The following are prohibited:

Over-animation

Long animations

Blocking transitions

Unnecessary parallax

Random easing

Random durations

Excessive bouncing

Continuous decorative animation

Motion without purpose

Layout shifts

Heavy CPU animations

Unoptimized SVG animations

Ignoring reduced motion

Animation inconsistency

Delayed feedback

Every identified anti-pattern must be resolved before release.

---

# Continuous Motion Improvement

Every major release shall include:

Motion Audit

↓

Performance Review

↓

Accessibility Review

↓

Consistency Review

↓

User Feedback Analysis

↓

Optimization

↓

Documentation Update

↓

Motion Roadmap

Motion quality shall continuously improve alongside the product.

---

# Validation Checklist

✓ Motion philosophy documented

✓ Motion categories defined

✓ Timing rules established

✓ Easing rules documented

✓ Performance guidelines defined

✓ Accessibility integrated

✓ Reduced motion supported

✓ Brand motion language documented

✓ AI rules established

✓ Review checklist completed

✓ Anti-patterns documented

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