# VISUAL QA & REGRESSION

Version: 1.0
Status: Official
Phase: 6 — Design System Bible
Authority: Mandatory

---

# 1. Purpose

Visual QA catches what tests cannot: broken layout, wrong tokens, invisible focus, and drift from design. Regression testing ensures yesterday's fixes stay fixed.

---

# 2. Review Checklist Per Screen

Run for every screen at **375px, 768px, 1440px** × **light, dark** = 6 captures minimum.

## 2.1 Layout

- [ ] No horizontal scroll at any width
- [ ] Grid spans match `05_Grid_&_Responsive.md` §2
- [ ] Spacing values all from the scale; layout gaps multiples of 8
- [ ] No overlapping elements, no clipped text
- [ ] Cards/tiles equal height within a row
- [ ] Sticky elements don't obscure content (focus, anchors)
- [ ] Zero layout shift on load (images, data, fonts)

## 2.2 Typography

- [ ] Every text style maps to a type-scale token
- [ ] Heading order sequential (no skipped levels)
- [ ] Body measure 45–75ch in reading views
- [ ] No orphan/widow headings alone on a page bottom (soft check)

## 2.3 Color & contrast

- [ ] All colors resolve to semantic tokens
- [ ] Focus ring ≥3:1 on every background it appears on
- [ ] Status uses icon + text + color
- [ ] Grayscale check: all states still distinguishable

## 2.4 States

- [ ] Hover, focus, active, disabled, loading, error all verified
- [ ] Loading states preserve dimensions
- [ ] Empty, no-results, permission-denied, error states present
- [ ] Toasts/modals/banners per `11_Feedback_&_Overlays.md`

## 2.5 Accessibility spot-check

- [ ] Keyboard-only completion of the primary flow
- [ ] Skip link works; `aria-current` on active nav
- [ ] axe: 0 critical, 0 serious
- [ ] Reduced-motion: no unexpected animation

## 2.6 Content

- [ ] Sentence case; no exclamation marks
- [ ] Error messages actionable, no internal details
- [ ] Numbers/dates/currency locale-formatted

---

# 3. Screenshot Testing

## 3.1 Tooling

- Storybook-based visual tests (Chromatic, Percy, or Loki) for components.
- Route-level screenshot tests (Playwright `toHaveScreenshot`) for the top 20 user flows.

## 3.2 Rules

- Baselines are captured on a **fixed environment**: fixed viewport, fixed fonts (bundled, not system), disabled animations (`prefers-reduced-motion` forced), masked dynamic content (avatars with timestamps, ads, random IDs).
- Every visual change PR must show the diff; reviewers approve or request changes on the diff itself.
- Never `--update-snapshots` blindly. Each baseline update is reviewed like code.
- New components and layout changes require new baselines in the same PR.
- Flaky diffs: fix the source of nondeterminism; do not increase the threshold beyond **0.1%** pixel difference.

## 3.3 What is diffed

| Layer | Scope | Threshold |
|---|---|---|
| Component | Every story, every state, both themes | 0.1% |
| Layout | Top 20 routes × 3 widths × 2 themes | 0.1% |
| Critical flows | Login, checkout, primary create/edit | 0% (exact) |

---

# 4. Cross-Browser / Device Matrix

| Tier | Browsers / devices | Frequency |
|---|---|---|
| Tier 1 (full) | Chrome (latest), Firefox (latest), Safari (latest), Edge (latest); iOS Safari (latest 2), Chrome Android (latest) | Every release |
| Tier 2 | Safari previous major, Samsung Internet, iPadOS Safari | Every release |
| Tier 3 | IE11 — **not supported**. Legacy Edge — not supported | — |

Device breakpoints to test physically or via cloud: 320×568, 375×667, 414×896, 768×1024, 1024×768, 1280×800, 1440×900, 1920×1080.

Additional checks:

- Touch: all targets ≥44×44px; no hover-only interactions on touch.
- Zoom: 200% text zoom and 400% page zoom retain all content.
- DPR: 1× and 3× rendering — icons and borders must not blur or double.
- OS: Windows (Chrome, Edge, Firefox), macOS (Safari, Chrome), iOS, Android.

---

# 5. Sign-Off

## 5.1 Roles

| Role | Signs off on |
|---|---|
| Engineer | §2 checklist self-review complete; CI green |
| Designer | Pixel match to approved design; visual states correct |
| QA | Matrix testing; flows pass; regressions absent |
| Accessibility reviewer | Keyboard, axe, contrast, screen-reader pass |

## 5.2 Process

1. Engineer completes §2, attaches 6 screenshots (3 widths × 2 themes) to the PR.
2. CI runs: lint, type, unit, a11y, visual diff. All green.
3. Designer reviews within 1 business day; requests changes on the diff.
4. QA runs the matrix for release candidates; logs defects with screenshots.
5. Accessibility reviewer runs the release checklist (`14_Accessibility_Standards.md` §6).
6. All four signatures recorded in the release ticket. No signature → no release.

## 5.3 Defect severity for visual QA

| Severity | Definition | Response |
|---|---|---|
| S1 | Broken layout, invisible content, contrast failure, keyboard trap | Block release |
| S2 | Off-token color/spacing, missing state, wrong typography | Block release |
| S3 | Minor optical misalignment (≤2px), suboptimal copy | Fix in sprint |
| S4 | Polish, nitpick | Backlog |

---

# 6. Regression Cadence

- **Per PR**: component + route visual diffs.
- **Nightly**: full top-20 route sweep across the matrix; failures triaged by 10:00 next day.
- **Per release**: manual §2 pass on 5 highest-traffic screens; accessibility release checklist.
- **Quarterly**: full design-system audit against this Bible; findings filed as RFCs.

A visual regression that ships to production is treated as an S1 defect with a same-day fix or revert.

---
END OF DOCUMENT
