# DOCUMENTATION & STORYBOOK

Version: 1.0
Status: Official
Phase: 6 — Design System Bible
Authority: Mandatory

---

# 1. Purpose

If a component is not documented, it does not exist. Documentation is the interface of the design system; Storybook is where it lives.

---

# 2. What Every Component Document Must Contain

| Section | Requirement |
|---|---|
| Name & status | Component name, `Stable` / `Beta` / `Deprecated` (+ removal date) |
| Purpose | 1–3 sentences: when to use it and when **not** to |
| Anatomy | Labeled diagram of parts (container, label, icon, etc.) |
| Props table | Name, type, default, description, allowed values for every public prop |
| Variants | One story per variant, rendered |
| Sizes | One story per size, rendered |
| States | One story per state: default, hover, focus, active, disabled, loading, error |
| Accessibility | Roles, keyboard behavior, ARIA attributes, contrast notes |
| Do / Don't | ≥2 pairs, with rendered examples (not text-only) |
| Usage example | Copy-pasteable code snippet for the common case |
| Related components | Links to alternatives and composable neighbors |
| Changelog | Version history for breaking/behavioral changes |

Missing any row → the component docs are incomplete and block release.

---

# 3. Story Standards

- File: `Button.stories.tsx` colocated with `Button.tsx`.
- Story names: `Primary`, `Secondary`, `Disabled`, `Loading`, `WithError`, `IconOnly` — PascalCase, behavior-first.
- Every story renders in the real layout context (padding, surface) via a decorator — never bare on white unless that is the actual usage.
- Controls: expose only public props; enum props use `argTypes` with allowed values.
- Add a `testId`-free approach; test with role/label queries.
- Include a `chromatic`/visual-regression annotation for any story that should be diffed.
- Docs page auto-generated from JSDoc/TSDoc comments on props — comments are mandatory on every prop.

Example prop documentation:

```ts
type ButtonProps = {
  /** Visual intent. Use `destructive` only for irreversible actions. */
  variant?: 'primary' | 'secondary' | 'ghost' | 'destructive' | 'link';
  /** Shows a spinner and blocks activation. Keeps the button width stable. */
  loading?: boolean;
};
```

---

# 4. Do / Don't Examples

Each component needs at least two rendered pairs:

- **Do**: correct composition with real content (real labels, real token colors).
- **Don't**: the common misuse — with a one-line explanation of why it's wrong.

Good patterns:

- Do: `<Button variant="primary">Create project</Button>` — one primary action per view.
- Don't: three primary buttons side by side — competes for attention.

The "Don't" example must render visibly wrong (wrong spacing, wrong color) so reviewers can see the difference, not just read about it.

---

# 5. Living Docs

- Docs build from source on every CI run; stale docs fail the build.
- A "Kitchen sink" story renders every component and variant on one page for visual diffing.
- The docs site shows the token reference (`01`–`05`) generated from the token JSON — never hand-maintained tables of values.
- Contribution guide (`§7`) lives in the docs site, not a wiki.
- Every docs page includes the last-updated commit hash and the owning team.

---

# 6. Versioning

Semantic versioning applied to the component library package:

| Change | Bump | Example |
|---|---|---|
| New component, new optional prop, new token | Minor | Adding `size="lg"` |
| Bug fix that does not change intended API | Patch | Focus ring offset fix |
| Removing/renaming a prop, changing a default, changing visual output for existing usage | **Major** | `onClick` → `onSelect` |
| Removing a component | **Major** + deprecation notice | |

Rules:

- Every breaking change ships with: migration guide, codemod (where feasible), and a deprecation period of ≥2 minor releases.
- Changelog generated from conventional commits (`feat:`, `fix:`, `BREAKING CHANGE:`).
- The docs site displays the installed version prominently.
- Consumer upgrade PRs must include a screenshot diff of affected screens.

---

# 7. Contribution Guide

1. Open an RFC issue (problem statement, evidence, proposal).
2. Fork the component package; create a branch.
3. Implement with full states, tokens, and accessibility.
4. Add/update stories and docs sections per §2.
5. Update the relevant Bible file if a standard changes.
6. Add tests: unit (behavior), visual (Storybook), a11y (axe).
7. Request review from: component maintainer, a designer, an accessibility reviewer.
8. Merge on green CI (lint, type, test, a11y, visual diff).
9. Release: minor for additions, major for breaks with migration notes.

First-time contributors get a `good-first-issue` label set and a template PR that pre-fills the §2 checklist.

---

# 8. Review Checklist for Docs PRs

1. All §2 sections present and accurate.
2. Props documented with TSDoc; table auto-generated.
3. Every state has a story.
4. ≥2 do/don't pairs, rendered.
5. Examples copy-paste and run.
6. Version/changelog updated correctly per §6.
7. Bible file updated if a standard changed.
8. Docs build green; no broken links.

---
END OF DOCUMENT
