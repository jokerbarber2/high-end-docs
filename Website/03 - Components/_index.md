---
title: "03 - Components"
tags: [barberlytics, website, components, index]
updated: 2026-07-20
type: index
---

# 03 - Components

Reusable components in `site/src/components/`. Split between shared chrome
(Header, Footer, Growthzilla Scripts) and decorative/animation components.

## Index

| Component | File | Doc |
|-----------|------|-----|
| Header | `Header.tsx` | [[Header]] |
| Footer | `Footer.tsx` | [[Footer]] |
| Growthzilla Scripts | `GrowthzillaScripts.tsx` | [[Growthzilla Scripts]] |
| Animated Logo | `AnimatedLogo.tsx` | [[Animated Logo]] |
| Hero (Metallic Spotlight) | `HeroMetallicSpotlight.tsx` | [[Hero (Metallic Spotlight)]] |
| Scissors Animations | `ScissorsCut.tsx`, `ScrollScissors.tsx` | [[Scissors Animations]] |
| Wave Background | `WaveBackground.tsx` | [[Wave Background]] |

## Cross-cutting notes

- [[Footer]] and [[Growthzilla Scripts]] are mounted once in the root layout;
  everything else is imported per page.
- [[Animated Logo]], [[Hero (Metallic Spotlight)]] and [[Wave Background]] are
  **not referenced by any page** in the current code (dead/preview code) — see
  [[99 - Backlog/Findings & Tech Debt]]. `WaveBackground` is only imported by
  `HeroMetallicSpotlight`, which is itself unused.
- Actively rendered animation components: `ScrollScissors` and `ScissorsCut` (both
  on [[Home]]).
