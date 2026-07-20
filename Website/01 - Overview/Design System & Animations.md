---
title: Design System & Animations
tags: [barberlytics, website, overview, overview]
updated: 2026-07-20
type: overview
---

# Design System & Animations

## Route
`internal`

## Functional

### Description
The visual language and the animation techniques used across the site. Styling is
centralized in `site/src/app/globals.css` (design tokens + all component classes);
Tailwind v4 is available but sparingly used.

### Design tokens (`globals.css` `:root`)
Dark theme only. Key custom properties:
- Backgrounds: `--bg: #0b0b0b`, `--bg-2: #0f0f10`, `--panel: #141414`, `--panel-2: #1a1a1a`.
- Text: `--ink: #f3f1ee`, `--muted: #a3a3a3`.
- Accents: `--accent: #555555`, `--accent-2: #666666` (muted metallic grey — the
  brand leans monochrome rather than a gold accent).
- Lines/shadow: `--line: rgba(255,255,255,0.08)`, `--shadow: 0 30px 80px rgba(0,0,0,0.6)`.
- Geometry: `--radius: 18px`, `--radius-lg: 26px`, `--container: 1120px`.

### Fonts
Loaded via Google Fonts `@import` at the top of `globals.css` (not `next/font`):
- **Manrope** (300–700) — body / UI.
- **Playfair Display** (500–700) — headings (`h1`–`h3`, section titles, etc.).

### Animation techniques
| Technique | Where | Notes |
|-----------|-------|-------|
| **framer-motion** | [[Scissors Animations]] (`ScissorsCut`) | `motion.div` with `clipPath` / `width` / `x` tweens on mount |
| **`requestAnimationFrame` + scroll** | `ScrollScissors` | Scroll-linked scissors that travels down the page as you scroll; blades "snip" via a sine function |
| **Canvas + Perlin noise** | [[Wave Background]] (`WaveBackground`) | Hand-rolled 2D Perlin noise wave field on `<canvas>`, cursor-reactive |
| **rAF + lerp + CSS vars** | [[Hero (Metallic Spotlight)]] (`HeroMetallicSpotlight`) | Cursor-following spotlight via `--spotlight-x/y` |
| **CSS keyframes** | Testimonial ticker, shop gallery marquee (home) | Duplicated DOM tracks for seamless loops |
| **Hero video** | Home hero | `hero-video.mp4` (desktop) + `hero-video-mobile.mp4`, mobile `playbackRate = 0.8` |

### Accessibility considerations found in code
- `HeroMetallicSpotlight` and `WaveBackground` respect
  `prefers-reduced-motion: reduce` and disable on mobile (`innerWidth <= 768`).
- Decorative animation layers are marked `aria-hidden="true"`.

## Technical

### Components
[[Scissors Animations]], [[Wave Background]], [[Hero (Metallic Spotlight)]],
[[Animated Logo]].

### State & contexts
Per-component `useRef`/`useState` (animation frame handles, dimensions, media-query matches).

### Endpoints consumed
`—`

### External dependencies
framer-motion; Google Fonts.

### Implementation notes
- The **metallic hero** component (`HeroMetallicSpotlight` + its `WaveBackground`)
  and the metallic SVG `AnimatedLogo` are **not mounted anywhere** — the live home
  hero is the video. They are effectively dead/preview code. See
  [[Hero (Metallic Spotlight)]], [[Animated Logo]], and
  [[99 - Backlog/Findings & Tech Debt]].
- `gsap` is a declared dependency but no component imports it.
