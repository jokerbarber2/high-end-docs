---
title: Home
tags: [barberlytics, website, pages, feature]
updated: 2026-07-20
type: feature
---

# Home

## Route
`/` — `site/src/app/page.tsx` (client component)

## Functional

### Description
The landing page. A long single-scroll marketing page: video hero, philosophy/about
teaser, services grid, shop gallery marquee, and an FAQ accordion. It is the primary
conversion surface, with multiple `Book Appointment` CTAs.

### Flows
1. Visitor lands on the hero (autoplaying muted looped background video, desktop and
   mobile variants). Primary CTA `Book Appointment` (`data-gz-book`) opens the
   Growthzilla booking modal; secondary `See Services` scrolls to `#services`.
2. A Google reviews pill (4.7 stars) links out to the Google reviews page; an
   auto-scrolling testimonial ticker cycles 5 hardcoded reviews.
3. **Services grid** — clicking a service card opens an in-page modal
   (`selectedService` state) with that service's long description. (These cards do
   not navigate to `/services/[slug]`; the header dropdown does.)
4. **Shop gallery** — CSS marquee of gallery images (duplicated track for a seamless loop).
5. **FAQ** — 13 questions in two columns; clicking toggles an accordion
   (`openFaq` index state). Some answers are JSX with links to `/gift-cards`,
   `/private-events`, `/careers`.

### Roles with access
Public visitor.

### Sub-features / actions
- Open booking modal (`data-gz-book`).
- Scroll to services.
- Open a service detail modal.
- Expand/collapse FAQ items.
- Outbound links: Google reviews, internal `/gift-cards`, `/private-events`, `/careers`.

## Technical

### Components
- `site/src/app/page.tsx`.
- [[Header]] (`@/components/Header`).
- [[Scissors Animations]] — `<ScrollScissors />` (scroll-linked) and `<ScissorsCut />`
  (hero one-shot).
- `next/image` for gallery/service images; native `<video>` for the hero.

### State & contexts
- `selectedService: string | null` — service modal.
- `openFaq: number | null` — FAQ accordion.
- `mobileVideoRef` — sets mobile hero video `playbackRate = 0.8` on mount.

### Endpoints consumed
`—` (booking is client-side Growthzilla).

### External dependencies
Growthzilla booking via `data-gz-book` ([[Growthzilla Scripts]]); Google reviews link.

### Implementation notes
- Home injects two inline JSON-LD blocks: `FAQPage` (mirrors the visible FAQ text)
  and `VideoObject` (hero video). See [[SEO & Metadata]].
- Home is the *only* place the "Services" overview exists (`#services` anchor); the
  home service cards open a modal rather than linking to detail pages, so home and
  the header expose services two different ways. See [[Services]].
- FAQ answer text is duplicated between the visible `faqData` array and the
  `FAQPage` JSON-LD — they must be kept in sync manually.
- Hero video sources use cache-busting query strings (`?v=2`).
