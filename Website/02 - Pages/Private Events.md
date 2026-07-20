---
title: Private Events
tags: [barberlytics, website, pages, feature]
updated: 2026-07-20
type: feature
---

# Private Events

## Route
`/private-events` — `site/src/app/private-events/page.tsx` (client) + `private-events/layout.tsx` (metadata)

## Functional

### Description
Short static page pitching the two-floor shop as a private-event venue (bachelor
parties, corporate meetings, gatherings). Its CTA routes to the contact form rather
than to booking.

### Flows
1. Hero ("Two Floors. One Unforgettable Experience.").
2. A single copy paragraph + `Inquire About Events` CTA linking to `#footer-form`
   (the contact form in the global [[Footer]]).
3. A three-image gallery of the event space.

### Roles with access
Public visitor.

### Sub-features / actions
- Jump to the footer contact form (`#footer-form`).

## Technical

### Components
- `site/src/app/private-events/page.tsx`, `private-events/layout.tsx`.
- [[Header]], `next/image`.
- Depends on the [[Footer]] contact form anchor (`#footer-form`) rendered by the root layout.

### State & contexts
`—`

### Endpoints consumed
`—` (the inquiry submits through the footer form, which POSTs to `formsubmit.co`;
see [[Footer]]).

### External dependencies
`—`

### Implementation notes
- Unlike other pages, the CTA is NOT a `data-gz-book` booking link — it deep-links
  to the footer contact form.
- Injects `EventVenue` JSON-LD (`maximumAttendeeCapacity: 30`, amenities).
