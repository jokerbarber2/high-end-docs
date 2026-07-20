---
title: Wave Background
tags: [barberlytics, website, components, feature]
updated: 2026-07-20
type: feature
---

# Wave Background

## Route
`internal` — `site/src/components/WaveBackground.tsx` (client component)

## Functional

### Description
A full-bleed animated line-field rendered on a `<canvas>`. It builds a grid of
points, displaces them with a hand-implemented 2D **Perlin noise** function to
create a slowly undulating wave of faint lines, and reacts to cursor/touch movement
(points near the pointer get pushed with spring-like friction/tension). Purely
atmospheric.

### Flows
1. On mount: sizes the canvas to its box, seeds a `Noise` instance, builds the point
   grid (`setLines`), and starts a `requestAnimationFrame` `tick` loop.
2. Each frame: smooths the mouse position/velocity, moves points via Perlin noise +
   cursor force, and redraws all lines (`rgba(255,255,255,0.06)`, 1px).
3. Listens to `resize`, `mousemove`, and `touchmove`; cleans up all listeners and
   cancels the frame on unmount.

### Roles with access
Public visitor (were it rendered).

### Sub-features / actions
`—` (decorative; `aria-hidden`).

## Technical

### Components
`site/src/components/WaveBackground.tsx`. Contains local `Grad` and `Noise` classes
(self-contained Perlin implementation) and a `CONFIG` object of tuning constants
(wave speed/amplitude, friction, tension, gaps).

### State & contexts
Refs only: `canvasRef`, `noiseRef`, `linesRef`, `mouseRef`, `frameRef`. `setLines`
is a `useCallback`; one `useEffect` drives the whole animation.

### Endpoints consumed
`—`

### External dependencies
`—` (no libraries; raw Canvas 2D API).

### Implementation notes
- Only imported by [[Hero (Metallic Spotlight)]], which is itself unused — so this
  component does not render anywhere in the live site. Dead/preview code, see
  [[99 - Backlog/Findings & Tech Debt]].
