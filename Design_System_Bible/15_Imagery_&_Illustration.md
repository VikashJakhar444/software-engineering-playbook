# IMAGERY & ILLUSTRATION

Version: 1.0
Status: Official
Phase: 6 — Design System Bible
Authority: Mandatory

---

# 1. Image Styles

| Style | Description | Use |
|---|---|---|
| **Product screenshot** | Clean UI capture, 1px `border-default`, `shadow-sm`, no device frame | Docs, feature pages, empty states |
| **Editorial photo** | Full-bleed, no border, natural color | Marketing hero, blog headers |
| **Portrait/avatar** | Square, `object-fit: cover`, circular crop for avatars | People, profiles |
| **Diagram/illustration** | Flat vector, brand palette, no gradients | Explainers, empty states, onboarding |
| **Pattern/texture** | Low-contrast brand tints | Section backgrounds only, never behind text |

Rules:

- One style per context. Never mix device-framed and flat screenshots in the same gallery.
- Screenshots are cropped to the relevant region — never ship a full desktop capture with browser chrome.
- No stock photos of handshakes, laptops-on-desks, or staged teams. Ever.
- Faces: real people only for testimonials/team pages, with consent on file.

---

# 2. Aspect Ratios

| Use | Ratio | Notes |
|---|---|---|
| Hero / marketing banner | 16:9 or 21:9 | Crop safe area centered |
| Card media | 16:9 | Uniform within a grid |
| Documentation screenshot | 16:10 or natural | Max width 100% of container |
| Blog header | 3:2 | |
| Avatar | 1:1 | 32/48/64px rendered |
| Gallery / masonry | Mixed, declared per item | Never crop to force uniformity in editorial layouts |
| Open Graph / social | 1200×630 | Mandatory for shareable pages |

- Always declare `aspect-ratio` in CSS to prevent layout shift.
- Never distort: `object-fit: cover` for fills, `contain` only for logos/diagrams where cropping is unacceptable.

---

# 3. Compression & Performance

| Format | Use | Budget |
|---|---|---|
| **AVIF** (preferred) or **WebP** | Photos, screenshots | ≤ 150 KB hero, ≤ 60 KB card |
| **SVG** | Icons, logos, flat illustrations | ≤ 20 KB; optimize, no embedded raster |
| **PNG** | Only when transparency + exact pixels required | ≤ 100 KB; convert otherwise |
| **GIF** | Forbidden | Use video (MP4/WebM) or Lottie instead |

Rules:

- Serve `srcset`/`sizes` with 1×/2× (and 3× for hero) variants.
- Lazy-load below-the-fold images (`loading="lazy"`); never lazy-load the LCP hero image.
- Set explicit `width`/`height` or `aspect-ratio` on every `<img>`.
- Total image weight on a standard page: ≤ 500 KB above the fold.
- Run images through a compressor in CI; reject files over budget.
- SVG: strip editor metadata, ensure `viewBox` present, no `<style>` blocks with IDs that can collide.

---

# 4. Alt Text Rules

| Image type | Rule | Example |
|---|---|---|
| Informative | Describe the content and function in one sentence | `alt="Bar chart showing monthly revenue rising from $12k in January to $31k in June"` |
| Decorative | `alt=""` (empty, not omitted) | Background textures, dividers |
| Functional (link/button image) | Describe the action | `alt="Edit profile"` |
| Redundant (adjacent caption visible) | `alt=""` | Figure with visible caption |
| Complex (chart, diagram) | Short `alt` + long description below or `aria-describedby` | See `13_Data_Display.md` §4.4 |
| Group / carousel | Describe the group; label individual slides | `alt="Customer testimonial, slide 2 of 5"` |

Prohibitions:

- No `alt="image"`, `alt="photo"`, `alt="screenshot"`, filename-based alt.
- No key words stuffed ("logo logo brand logo").
- Do not end alt text with a period unless it's a full sentence — actually, do: complete sentences get a period.
- Captions and alt text must not duplicate each other verbatim.

---

# 5. Illustration Tone

- **Style**: flat, geometric, limited palette (brand + 2 neutrals + 1 status accent), 1.5–2px stroke consistent with `07_Iconography.md`.
- **Tone**: calm, competent, slightly warm. Never cartoonish, never childish, never meme-y.
- **People**: diverse in an unremarkable way — no stereotyped representation. Simplified forms (no detailed facial features beyond minimal marks) unless the illustration is a portrait.
- **Content**: show the outcome or the action, not abstract metaphors ("idea lightbulb" is banned).
- **Empty states**: one illustration per empty-state variant; keep them under 240×180px; pair with text + CTA (see `11_Feedback_&_Overlays.md` §4).
- **Onboarding**: sequence of ≤4 illustrations sharing one scene/composition to imply progress.
- Illustrations must pass contrast against the surface they sit on (3:1 for meaningful graphics) in both themes; ship a dark variant.
- No illustrations in error messages for data loss, security warnings, or billing failures — these use text only.

---

# 6. When to Use a Placeholder

| Situation | Placeholder type |
|---|---|
| Image failed to load | Neutral surface with image icon + alt text fallback |
| Content image not yet provided (CMS draft) | Fixed-ratio skeleton with centered image icon |
| Avatar with no photo | Initials on a deterministic hue derived from user ID (contrast-checked) |
| Video not yet rendered | Poster frame + play affordance |
| Chart with no data | Empty state per `13_Data_Display.md`, not a gray box |
| Loading | Skeleton matching exact final dimensions — never a spinner inside an image box |

Rules:

- Placeholders must occupy the exact final dimensions (zero CLS).
- Never use a gray box as a permanent state; every placeholder resolves or shows an error with Retry.
- Placeholder styling uses `bg-canvas` + `border-default`, no illustrations of their own.

---

# 7. Review Checklist

1. Correct style and aspect ratio; `aspect-ratio` declared.
2. Under weight budget; `srcset` provided; below-fold images lazy-loaded.
3. Alt text follows §4 table; decorative images have `alt=""`.
4. Illustration tone and palette conform; dark variants exist.
5. Placeholders sized to final dimensions.
6. No stock clichés, no GIFs, no device-framed screenshots mixed with flat ones.

---
END OF DOCUMENT
