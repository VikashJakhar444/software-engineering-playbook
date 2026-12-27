# DESIGN TO DEVELOPMENT PLAYBOOK

Version: 1.0
Status: Official
Phase: 4 — Engineering Playbooks
Authority: Mandatory

---

# 1. Trigger

A design file (Figma, Sketch, or equivalent) is marked "Ready for Dev" by the designer, or an engineer begins implementing a designed screen. Ambiguity found during build does not restart this playbook informally — it uses Section 7.

---

# 2. Roles

- **Designer** — owns the design, answers intent questions, approves visual QA.
- **Frontend Engineer** — implements, extracts tokens, runs pixel QA.
- **Tech Lead** — arbitrates unresolved intent questions, approves component deviations.
- **QA / Implementer** — runs cross-viewport and state coverage checks.

---

# 3. Handoff Gate (Before Build Starts)

A design is Ready for Dev only when all are true:

- [ ] All screens/states present: default, loading, empty, error, disabled, success, hover/focus, and any conditional variant.
- [ ] Responsive behavior defined for at least: mobile (< 640), tablet (640–1024), desktop (> 1024). If only one breakpoint is drawn, the intent for others is stated in writing.
- [ ] Content rules stated: what happens when the title is 2 lines vs 10, when the list has 0 vs 10,000 items, when the name contains emoji or RTL text.
- [ ] Interactive behavior defined: click targets, keyboard order, focus states, transitions (with duration if non-default).
- [ ] Accessibility notes: contrast concerns flagged, icon-only buttons labeled, modal focus trap stated.
- [ ] Design tokens exported or the source of truth for values identified.
- [ ] Open questions resolved or explicitly deferred with an owner.

**If the gate fails:** build does not start. The engineer lists missing items in the design ticket; the designer completes them. "We'll figure it out in code" is how divergence begins.

---

# 4. Token Extraction

1. **Inventory values from the design:** colors, type sizes, spacing scale, radii, shadows, z-index layers, motion durations/easings, breakpoints.
2. **Map to the existing token system** (design tokens, CSS variables, theme file — whatever the codebase uses). Never introduce a second source of truth.
3. **Diff, don't duplicate:**
   - Value matches an existing token → use the token.
   - Value is new and intentional → add a token with a name from the domain scale (`color.surface.raised`, `space.4`), not `gray-200-500`.
   - Value is new but off-scale (e.g., 13px type, 7px radius) → ask the designer: intentional or artifact? Off-scale values are suspect until confirmed.
4. **Record the mapping** in the PR: design property → token used. Unmapped literals in the diff get a comment.

**Rule:** raw hex, px, and ms values in component code are a review finding unless they are one-off documented exceptions.

---

# 5. Component Mapping

1. **Search the component library first.** For each design element, classify:
   - **Exists as-is** — use it. No forks.
   - **Exists with props/variants** — extend via props only; no copy-paste-modify.
   - **Exists but visually different** — designer confirms whether the difference is intentional; if yes, add a variant to the library, do not inline a custom version in a feature.
   - **Genuinely new** — build it in the library (not in the feature folder), with tests, storybook/stories or equivalent, and designer sign-off on the built version.
2. **Composition over duplication.** If the design shows three similar cards, they are one component with three data states — not three components.
3. **State coverage:** every interactive component implements the full state matrix from the design (or the library default if the design omits it: hover, active, focus-visible, disabled, loading).
4. **Record deviations:** any place the build intentionally differs from the design (performance, accessibility, platform convention) is listed in the PR with the reason and designer acknowledgment.

---

# 6. Pixel QA

Run after implementation, before review request:

1. **Overlay method:** screenshot the build at each breakpoint, place at 50% opacity over the design, check alignment. Differences > 2px on spacing, > 1px on borders, or any color mismatch are findings.
2. **Viewport matrix:** 375×667, 768×1024, 1280×800, 1920×1080 minimum. If the design defines other breakpoints, include them.
3. **State pass:** tab through the full keyboard order; check focus-visible on every interactive element; check hover on pointer devices.
4. **Content stress:** load with the longest realistic string, the empty state, the 100-item list, and a 404/error API response.
5. **RTL check** if the product supports RTL locales.
6. **Cross-browser:** target browsers per the support policy (default: latest 2 of Chrome, Firefox, Safari, Edge; iOS Safari current and previous major).
7. **Record findings** as a checklist in the PR. Every line is fixed or explicitly waived by the designer.

**Pixel QA is the implementer's job, not QA's or the designer's alone.** The designer runs a final visual sign-off after the implementer's pass.

---

# 7. Handling Ambiguity

Escalation ladder, timeboxed:

1. **Self-serve (15 min):** check the design file for annotations, comments, and linked specs; check the component library docs; check similar existing screens in the product.
2. **Ask the designer (same day, async with a screenshot):** "In this state, when X, should Y happen? A or B?" — always propose options, never open questions.
3. **Tech Lead + Designer decision (within 1 business day):** recorded as a comment on the design ticket. This becomes the precedent for similar cases.
4. **Product Owner for intent questions** (what the feature should do, not how it looks): answered within 1 business day.

**Build-with-assumption rule:** if an answer is needed and no one is available, the engineer may build with a clearly labeled assumption (comment in code + PR note) only if the assumption is reversible within 1 hour. Irreversible assumptions (data model, API shape) wait for an answer.

**Never:** silently invent behavior, ship a "close enough" state, or change the design during implementation without the designer's acknowledgment.

---

# 8. Review Additions (Frontend PRs)

In addition to Playbook 04 checks:

- [ ] Tokens used; no stray literals.
- [ ] Component library used; no feature-local forks of shared components.
- [ ] All design states present.
- [ ] Keyboard navigation and focus states work.
- [ ] Contrast meets WCAG AA for text and UI components (4.5:1 text, 3:1 large text and boundaries).
- [ ] Responsive matrix passes.
- [ ] Pixel QA checklist attached.
- [ ] No layout shift on load (CLS < 0.1) for content the design specifies.

---

# 9. Escalation

| Condition | Escalate to | Time |
|---|---|---|
| Design missing states or breakpoints | Designer; build of affected parts paused | Same day |
| Design intent question unresolved after async ask | Tech Lead + Designer | 1 business day |
| Component library gap | Designer + Tech Lead decide: extend library vs accept deviation | 1 business day |
| Pixel QA reveals systematic design/code mismatch | Tech Lead; if > 3 screens affected, halt build and re-align | Same day |

---

# 10. Verification

- Handoff gate checklist completed before build.
- Token mapping recorded in the PR.
- Pixel QA checklist complete with designer visual sign-off.
- Zero unwaived findings at merge.

---
END OF DOCUMENT
