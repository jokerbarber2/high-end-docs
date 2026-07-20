---
title: Hero (Metallic Spotlight)
tags: [barberlytics, website, components, feature]
updated: 2026-07-20
type: feature
---

# Hero (Metallic Spotlight)

## Route
`internal` — `site/src/components/HeroMetallicSpotlight.tsx` (client component)

## Functional

### Description
A cursor-reactive "metallic spotlight" hero wrapper. It layers a dark base, an
optional animated [[Wave Background]], a cursor-following radial glow, a vignette,
and a noise/grain texture, then renders `children` on top. Intended as a premium
hero backdrop.

### Flows
1. On mount it reads `prefers-reduced-motion` and whether the viewport is mobile
   (`<= 768px`).
2. If motion is allowed and not mobile: a `requestAnimationFrame` loop lerps the
   spotlight toward the cursor position (`0.08` factor for a slow, luxurious feel),
   writing `--spotlight-x` / `--spotlight-y` CSS variables. Mouse move updates the target.
3. If reduced-motion or mobile: the wave is skipped and the glow renders in a static
   (`spotlight-static`) position.

### Roles with access
Public visitor (were it rendered).

### Sub-features / actions
`—` (backdrop; interactivity is the cursor glow only).

## Technical

### Components
`site/src/components/HeroMetallicSpotlight.tsx`; imports [[Wave Background]]
(`./WaveBackground`).

### State & contexts
`isMobile`, `reducedMotion` (`useState`); `containerRef`, `spotlightRef`,
`animationRef`, `targetPos`, `currentPos` (`useRef`). Two `useEffect`s (media/resize
listeners; the rAF animation loop).

### Endpoints consumed
`—`

### External dependencies
`—` (self-contained; CSS classes in `globals.css`).

### Implementation notes
- **Not mounted anywhere** — the live [[Home]] hero is a background video, not this
  component. Since this is the only importer of [[Wave Background]], that component
  is transitively unused too. Dead/preview code — see
  [[99 - Backlog/Findings & Tech Debt]].
