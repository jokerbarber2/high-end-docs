---
title: About
tags: [barberlytics, website, pages, feature]
updated: 2026-07-20
type: feature
---

# About

## Route
`/about` — `site/src/app/about/page.tsx` (client) + `about/layout.tsx` (metadata)

## Functional

### Description
Static "about us" marketing page: brand story, differentiators, and a closing CTA.
Purely informational — no interactivity beyond the standard booking CTA.

### Flows
1. Hero band with heading and subhead.
2. "What Makes High End Different?" story column + a single gallery image.
3. "Why Choose" — four value cards (customer experience, master barbers,
   craftsmanship, from customer to client).
4. "How Long..." legacy/history section (established 2003, Morris County service area).
5. CTA section: `Book Appointment` (`data-gz-book`) + `View Services` (`/#services`).

### Roles with access
Public visitor.

### Sub-features / actions
- Open booking modal.
- Navigate to `/#services`.

## Technical

### Components
- `site/src/app/about/page.tsx`, `about/layout.tsx`.
- [[Header]], `next/image`.

### State & contexts
`—` (marked `"use client"` only to host `<Header />`; no local state).

### Endpoints consumed
`—`

### External dependencies
Growthzilla booking via `data-gz-book`.

### Implementation notes
- Injects `AboutPage` JSON-LD (with nested `Barbershop` + employees + speakable
  selectors `.about-story`, `.legacy-content`). Metadata comes from `about/layout.tsx`.
- All copy is hardcoded JSX (no CMS/data source).
