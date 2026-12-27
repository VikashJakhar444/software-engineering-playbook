# MOTION & ANIMATION

Version: 1.0
Status: Official
Phase: 6 — Design System Bible
Authority: Mandatory

---

# 1. Purpose

Motion explains spatial relationships, confirms actions, and maintains continuity. Motion that does not do one of these three things is removed. Animation is never decorative.

---

# 2. Duration Scale

| Token | Value | Use |
|---|---|---|
| `duration-instant` | 0ms | State swaps that must feel immediate (toggle fill) |
| `duration-fast` | 100ms | Hover/press feedback, color changes |
| `duration-base` | 180ms | Dropdowns, tooltips, small expands |
| `duration-slow` | 260ms | Panels, drawers, accordions |
| `duration-emphasis` | 400ms | Page transitions, hero reveals |
| `duration-delay` | 50ms | Stagger step between list items |

Rules:

- Anything above `400ms` is a defect for UI feedback. Long sequences must be composed of ≤400ms steps.
- Hover/feedback transitions never exceed `duration-fast`.
- Never animate `width`, `height`, `top`, `left` for layout. Animate `transform` and `opacity` only.

---

# 3. Easing Curves

| Token | CSS | Use |
|---|---|---|
| `ease-standard` | `cubic-bezier(0.2, 0, 0, 1)` | Default for most motion |
| `ease-enter` | `cubic-bezier(0, 0, 0.2, 1)` | Elements entering (decelerate) |
| `ease-exit` | `cubic-bezier(0.4, 0, 1, 1)` | Elements exiting (accelerate) |
| `ease-emphasized` | `cubic-bezier(0.2, 0, 0, 1)` with longer duration | Hero, large surface transitions |
| `ease-linear` | `linear` | Progress bars, spinners only |

Rules:

- Enter with `ease-enter`, exit with `ease-exit`. Never reverse them.
- No `ease-in-out` defaults for entrance; it feels sluggish for entering UI.
- Bounce/overshoot easing (`cubic-bezier` overshooting > 1.02) is forbidden in enterprise UI.

---

# 4. Purposeful Motion

## 4.1 Enter

- Fade + 8px translate along the axis of arrival (from below for bottom sheets, from the trigger edge for menus).
- Opacity 0 → 1, transform offset → 0, duration `duration-base` (surfaces) or `duration-fast` (small elements).
- Scale enters: 0.96 → 1 only for popovers and modals; never for lists.

## 4.2 Exit

- Same axis, reversed, duration `duration-fast` (faster than enter — leaving should feel quicker).
- Exit runs before the DOM node is removed; stagger exits by `duration-delay` for lists.

## 4.3 Feedback

- Success: a 150ms checkmark draw or a 100ms background flash of `success-subtle`. No confetti in operational UI.
- Error: 100ms horizontal shake of ≤4px, once. Never loop.
- Loading: indeterminate spinner at 1s linear loop; determinate progress bar animates width with `ease-standard`.
- Press: `transform: scale(0.98)` for `duration-fast` on pointer-down, restore on release.

## 4.4 Layout / spatial

- Accordion/expand: animate `grid-template-rows: 0fr → 1fr` or `transform`, duration `duration-slow`.
- Page transitions: crossfade only, ≤200ms; never slide the entire page.
- Shared element transitions are permitted only for media/lightbox opens.

---

# 5. Reduced-Motion Support

Mandatory. Wrap all non-essential motion:

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}
```

Additional rules:

- Under reduced motion, replace transform-based entrances with instant opacity swaps.
- Keep progress indicators (spinners, progress bars) functional — they communicate system state, not decoration; slow them to 2s per rotation instead of removing.
- Parallax, auto-playing carousels, and scroll-linked effects are fully disabled.
- Every component with motion must be manually tested with reduced-motion enabled.

---

# 6. Performance Rules

- Animate only `transform` and `opacity`. Layout-triggering properties are a defect.
- Target ≤ 8ms of script work per animation frame; no main-thread JS animation loops where CSS will do.
- Prefer `will-change` on an element only immediately before animating; remove it after.
- Maximum 10 simultaneously animating elements in a viewport; stagger list entrances at `duration-delay`.
- No `box-shadow` animation on large surfaces; use pre-built shadow tokens or `opacity` on a shadow layer.
- Animations must not cause cumulative layout shift (CLS contribution = 0).
- Frame budget: 60fps on a mid-tier device (2019 laptop / mid-range phone). Test with DevTools performance recording at 4× CPU throttle.

---

# 7. Review Checklist

1. Duration from the scale; ≤400ms for UI feedback.
2. Easing from the scale; correct enter/exit curves.
3. Only `transform`/`opacity` animated.
4. `prefers-reduced-motion` handled.
5. Motion has a stated purpose (enter, exit, or feedback).
6. No layout shift, no frame drops at 4× CPU throttle.
7. Exit animation completes before DOM removal.

---
END OF DOCUMENT
