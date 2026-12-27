# FRONTEND & UI PROMPTS

Version: 1.0
Status: Official
Phase: 7 — AI Prompt Library
Authority: Mandatory

---

# Purpose

Prompts for component generation, accessibility fixes, layout debugging, design-token application, and responsive audits — tuned for consistent, accessible output.

---

# 1. Component Generation Prompt

```
Build a [component type: dropdown / modal / data table / etc.] with:

Framework: [React + TypeScript / Vue / etc.]
Design tokens: [reference token names or paste token values]
Variants: [list]
States: default, hover, focus-visible, active, disabled, loading, error (adjust as needed)
Accessibility: WCAG2.1 AA; keyboard navigation; correct ARIA roles

Requirements:
- Typed props with JSDoc on each
- Controlled and uncontrolled usage where applicable
- No inline styles; use [Tailwind/CSS modules/vanilla-extract]
- Composable: allow className override
- Include a usage example at the bottom

Do not invent colors or spacing — use only the tokens provided.
```

---

# 2. Accessibility Fix Prompt

```
Audit this component for WCAG2.1 AA issues:

[PASTE JSX/HTML + CSS]

Check specifically:
1. Color contrast (state computed ratios where guessable)
2. Keyboard: focus order, focus-visible, trap in modals, Escape handling
3. ARIA: roles, labels, live regions for async updates
4. Forms: label association, error announcement, required state
5. Images/media: alt text, captions

Output a table: Issue | WCAG criterion | Severity | Exact fix (code).
Then apply all fixes in a full corrected version.
```

---

# 3. Layout Debug Prompt

```
This layout breaks at [width] / on [device]:

[PASTE component + CSS] + [describe the bug: overflow, wrap, alignment]

Known constraints: [e.g., "navbar must stay one line", "card heights vary"]

Diagnose:
1. Root cause (box model, flex/grid behavior, min-width, positioning)
2. Fix options ranked by robustness
3. Recommended fix with corrected code
4. Regression risks at other breakpoints

Prefer flex/grid intrinsic solutions over fixed pixel values.
```

---

# 4. Responsive Audit Prompt

```
Review this page for responsive quality across [320,768,1024,1440]px:

[PASTE component tree + styles]

Report:
- Breakpoints where content overflows or becomes unusable
- Touch target sizes below44×44px
- Text smaller than16px on mobile inputs (iOS zoom trigger)
- Tables/lists that need mobile-specific presentation
- Images without responsive sizing

For each: severity, exact CSS/component change, tested-width reasoning.
```

---

# 5. Design Token Application Prompt

```
Rewrite this component to use ONLY design tokens:

Tokens available:
[PASTE token list: --color-primary-600, --space-4, --radius-md, --text-sm, etc.]

Component code: [PASTE]

Rules:
- Replace every raw value (hex, px, rem, font-weight number) with a token
- If no token exists for a value, flag it in a "missing tokens" list instead of inventing one
- Output: corrected code + missing-token report
```

---

# 6. State Management Prompt

```
Review this component's state handling:

[PASTE code]

Identify:
- State that should be derived, not stored
- Props drilling that warrants composition or context
- Async state gaps (missing loading/error/empty handling)
- Effects doing too much (fetching + transforming + subscribing)
- Stale closure / race risks

For each: the problem, the scenario where it bites, and a minimal refactor.
```

---

# 7. Performance Prompt

```
This UI janks / re-renders excessively:

[PASTE code + profile observations if any]

Analyze:
1. Unnecessary re-renders (missing memo, unstable props, context churn)
2. Expensive work in render path (sorting, filtering, large lists without virtualization)
3. Layout thrash (read-then-write loops, forced reflow)
4. Asset issues (unoptimized images, unthrottled fonts)

Rank fixes by measured-or-estimated impact. Include a way to verify each fix (React Profiler, Lighthouse metric, Performance panel).
```

---

# 8. Empty & Loading States Prompt

```
Design loading, empty, and error states for:

[PASTE screens/features list]

For each screen provide:
- Loading: skeleton shape matching final layout (not a bare spinner where layout is known)
- Empty: what happened, why, and the primary action to proceed
- Error: what failed, what the user can do, retry affordance, support path
- Partial data: how progressive rendering behaves

Output as a table: Screen | State | Copy | Visual | Action.
```

---

# 9. Anti-Patterns (Never Prompt For)

- "Make it pop" without tokens/reference — demand concrete direction.
- "Fix accessibility" without the code — demand the actual markup.
- Inline styles as the solution to layout bugs.
- AI-invented ARIA roles where native elements suffice — always prefer semantic HTML.

---

# 10. Quality Checklist

- [ ] Components specify states + accessibility requirements
- [ ] Token prompts block invented values
- [ ] Layout prompts demand regression reasoning across breakpoints
- [ ] Performance prompts demand verification method per fix
- [ ] Every output reviewed against keyboard + contrast before merge

---

END OF DOCUMENT
