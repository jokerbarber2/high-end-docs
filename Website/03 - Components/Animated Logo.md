---
title: Animated Logo
tags: [barberlytics, website, components, feature]
updated: 2026-07-20
type: feature
---

# Animated Logo

## Route
`internal` — `site/src/components/AnimatedLogo.tsx`

## Functional

### Description
A pure inline-SVG rendering of the High End Barbershop crest (the "HE" monogram with
crossed scissors), sized to fill its container (`viewBox 0 0 893 1175`). The SVG
includes a dedicated `<g className="scissors-group">` and CSS hooks (`logo-svg`,
`scissors-blade`) intended for CSS/animation, and layered fills (dark grey base +
near-white top layer) that give a metallic look.

### Flows
`—` (presentational; no interaction).

### Roles with access
Public visitor (were it rendered).

### Sub-features / actions
`—`

## Technical

### Components
`site/src/components/AnimatedLogo.tsx` — a stateless functional component returning SVG.

### State & contexts
`—` (plain function, not even `"use client"`).

### Endpoints consumed
`—`

### External dependencies
`—`

### Implementation notes
- **Not imported by any page or component** in the current codebase — dead/preview
  code. The live logo in [[Header]] and [[Thank You]] is a raster `/logo.png`. See
  [[99 - Backlog/Findings & Tech Debt]].
