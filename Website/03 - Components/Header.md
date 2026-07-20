---
title: Header
tags: [barberlytics, website, components, feature]
updated: 2026-07-20
type: feature
---

# Header

## Route
`internal` — `site/src/components/Header.tsx` (client component)

## Functional

### Description
The top navigation bar, rendered individually by each page (not by the root
layout). Desktop shows a logo, an inline nav with a Services dropdown, and a
`Book appointment` CTA. Mobile shows a hamburger that opens a full-screen menu.

### Flows
1. Desktop nav links: Home, About, Gift Card, a **Services** dropdown (6 service
   detail links, e.g. `/services/executive-service`), Private Events, Blog, "Now Hiring!".
2. The `Book appointment` button carries `data-gz-book` → opens the Growthzilla
   booking modal ([[Growthzilla Scripts]]).
3. Mobile: hamburger toggles `menuOpen`; the overlay menu lists the sections and a
   book CTA, plus phone/email contact links. Opening the menu locks body scroll
   (`document.body.style.overflow = "hidden"`).

### Roles with access
Public visitor.

### Sub-features / actions
- Navigate to any section/service.
- Open booking modal (`data-gz-book`).
- Toggle mobile menu; `tel:`/`mailto:` contact links.

## Technical

### Components
`site/src/components/Header.tsx`. Logo is a plain `<img src="/logo.png">` (not `next/image`).

### State & contexts
`menuOpen: boolean` (`useState`). `useEffect` toggles body overflow based on `menuOpen`.

### Endpoints consumed
`—`

### External dependencies
Growthzilla booking via `data-gz-book`.

### Implementation notes
- The desktop Services dropdown links to the 6 `/services/[slug]` detail pages,
  while the "Services" trigger itself and the mobile "Services" item point to
  `/#services` (the home section). See [[Services]].
- Navigation uses plain `<a>` tags (full navigations), not `next/link`.
