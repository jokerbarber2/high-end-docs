---
title: Tech Stack
tags: [barberlytics, website, overview, overview]
updated: 2026-07-20
type: overview
---

# Tech Stack

## Route
`internal`

## Functional

### Description
Dependency, tooling, and deployment overview for the `site/` Next.js app.

### Dependencies (`site/package.json`)
Runtime:
- `next` `16.1.6` — App Router.
- `react` / `react-dom` `19.2.3`.
- `framer-motion` `^12.33.0` — used by [[Scissors Animations]].
- `gsap` `^3.14.2` — **declared but not imported** in current source; scroll/wave
  animation is done with `requestAnimationFrame` + canvas + CSS instead.

Dev / build:
- `tailwindcss` `^4` + `@tailwindcss/postcss` — Tailwind v4 via PostCSS.
- `typescript` `^5`, `@types/*`.
- `eslint` `^9` + `eslint-config-next` `16.1.6`.

### Scripts
| Script | Command | Purpose |
|--------|---------|---------|
| `dev` | `next dev` | Local dev server |
| `build` | `next build` | Production build (SSG for `services/[slug]` + `blog/[slug]`) |
| `start` | `next start` | Serve the production build |
| `lint` | `eslint` | Lint |

### Build & deploy
- Hosted on **Vercel** (custom favicon/icon generated at build via `next/og` in
  `site/src/app/icon.tsx`; `metadataBase` is `https://highendbarbershop.com`).
- Dynamic routes are statically generated at build time through
  `generateStaticParams` (6 service slugs, 51 blog slugs).
- Static assets (images, hero videos, `favicon-source.png`, `logo.png`) live in
  `site/public/`.

## Technical

### Components
`—`

### State & contexts
`—`

### Endpoints consumed
`—`

### External dependencies
- Google Fonts (Manrope, Playfair Display) via `@import` in `globals.css`.
- Growthzilla widget hosts (`book.appt.cm`, `widgets.growthzilla.com`) — see [[Growthzilla Scripts]].
- `formsubmit.co` for the footer contact form — see [[Footer]].
- Google Maps embed iframe in [[Footer]].

### Implementation notes
- `gsap` is dead weight until something imports it — flagged in
  [[99 - Backlog/Findings & Tech Debt]].
- Tailwind v4 is configured but the bulk of styling is the hand-written
  `globals.css` (see [[Design System & Animations]]).
