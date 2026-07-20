---
title: Thank You
tags: [barberlytics, website, pages, feature]
updated: 2026-07-20
type: feature
---

# Thank You

## Route
`/thank-you` — `site/src/app/thank-you/page.tsx` (Server Component)

## Functional

### Description
Post-booking confirmation page. This is the **redirect target after a successful
Growthzilla booking** — the booker's `bookingCallback` sets
`window.location.href = "/thank-you"` ([[Growthzilla Scripts]] / [[Growthzilla Booking]]).
It is `noindex, nofollow`.

### Flows
1. Visitor completes a booking in the Growthzilla modal (from any `[data-gz-book]`
   CTA anywhere on the site).
2. Growthzilla's `bookingCallback` fires → browser navigates to `/thank-you`.
3. The page shows a confirmation hero (animated checkmark) and informational cards:
   Location + Get Directions, "Before You Arrive", "What to Expect", "Why Clients
   Keep Coming Back", "Stay Sharp Between Visits", and "Stay Connected" (social links).

### Roles with access
Public visitor (arriving post-booking; the page is also directly reachable but noindexed).

### Sub-features / actions
- Get Directions (Google Maps link).
- Return home (logo link).
- Follow social links (Instagram, Facebook, YouTube).

## Technical

### Components
- `site/src/app/thank-you/page.tsx` — static content, no client hooks.
- Does **not** render [[Header]] (it uses its own logo link) but does get the global
  [[Footer]] from the root layout.

### State & contexts
`—`

### Endpoints consumed
`—`

### External dependencies
Reached via the Growthzilla booking callback; no scripts of its own.

### Implementation notes
- Metadata sets `robots: { index: false, follow: false }` — see [[SEO & Metadata]].
- The redirect is a hard `window.location.href` assignment (full navigation), not a
  Next.js client route push.
