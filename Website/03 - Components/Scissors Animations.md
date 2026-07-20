---
title: Scissors Animations
tags: [barberlytics, website, components, feature]
updated: 2026-07-20
type: feature
---

# Scissors Animations

## Route
`internal` — `site/src/components/ScissorsCut.tsx` and `site/src/components/ScrollScissors.tsx` (both client components)

## Functional

### Description
Two decorative scissors animations, both used on [[Home]]:
- **`ScissorsCut`** — a one-shot "cutting" animation: a dashed "uncut" line is wiped
  away left-to-right while a "cut trail" grows and a scissors icon travels across.
  Runs shortly after mount.
- **`ScrollScissors`** — a scroll-linked scissors that travels vertically down the
  page as you scroll, trailing a "cut line", with the two blades opening/closing
  ("snipping"). Only visible after scrolling past ~85% of the viewport height.

### Flows
- `ScissorsCut`: on mount, measures its width, waits 500 ms, then plays framer-motion
  tweens (`clipPath`, `width`, `x`) with a shared 2.5 s eased transition (delay 0.8 s).
- `ScrollScissors`: a passive `scroll` listener (throttled via `requestAnimationFrame`)
  computes scroll percentage; translates the scissors with `translate3d` (GPU),
  grows the line's height, and rotates the blades by `sin(pct * π * 14) * 7°`.

### Roles with access
Public visitor.

### Sub-features / actions
`—` (both are `aria-hidden` decorative overlays).

## Technical

### Components
- `ScissorsCut.tsx` — uses `framer-motion` (`motion.div`).
- `ScrollScissors.tsx` — plain refs + rAF + inline SVG (`topBladeRef`, `bottomBladeRef`).

### State & contexts
- `ScissorsCut`: `width`, `hasAnimated` (`useState`), `containerRef`; resize listener.
- `ScrollScissors`: refs only; a single `useEffect` scroll listener with a `ticking` guard.

### Endpoints consumed
`—`

### External dependencies
`framer-motion` (ScissorsCut only).

### Implementation notes
- Both are rendered on the home page ([[Home]]): `<ScrollScissors />` near the top of
  `<main>` and `<ScissorsCut />` inside the hero content.
- These are the only animation components actually mounted in production (contrast
  with the unused [[Hero (Metallic Spotlight)]] / [[Wave Background]] / [[Animated Logo]]).
