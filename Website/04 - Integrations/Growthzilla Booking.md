---
title: Growthzilla Booking
tags: [barberlytics, website, integrations, feature]
updated: 2026-07-20
type: feature
---

# Growthzilla Booking

## Route
`internal` — implemented in [[Growthzilla Scripts]] (`site/src/components/GrowthzillaScripts.tsx`)

## Functional

### Description
The site's appointment-booking modal, provided by Growthzilla. It is the primary
conversion path: any `[data-gz-book]` element opens it, and a completed booking
redirects to [[Thank You]].

### Flows
1. Two scripts load in order: `gzbooker.js` (the engine, `window.GZBOOKER`) and a
   JSONP config request
   `https://book.appt.cm/remote/api/booking/config/<BUSINESS_ID>?callback=GZBOOKER.configure`.
2. `GZBOOKER.init({ businessId, disableDefaultButton: true, bookingCallback })` runs
   once. `disableDefaultButton` hides Growthzilla's own launcher so site CTAs drive it.
3. A document-level click listener opens the modal on any `[data-gz-book]` click
   (`GZBOOKER.show()`), polling up to ~10 s if the widget is still loading.
4. `bookingCallback` → `window.location.href = "/thank-you"`.

### Roles with access
Public visitor.

### Sub-features / actions
- Open the booking modal from any page's Book CTA.
- Complete a booking → redirect to `/thank-you`.

## Technical

### Components
[[Growthzilla Scripts]]; every `data-gz-book` CTA across [[Home]], [[About]],
[[Services]], [[Blog]], [[Header]].

### State & contexts
`bookerReady` ref (one-time init guard); document click delegation.

### Endpoints consumed
External Growthzilla only:
- `GET https://book.appt.cm/js/gzbooker.js`
- `GET https://book.appt.cm/remote/api/booking/config/<BUSINESS_ID>?callback=GZBOOKER.configure` (JSONP)

### External dependencies
Growthzilla booking widget (`book.appt.cm`).

### Implementation notes
- **`businessId = c4f7c0d3-9bde-44bf-97b1-617296f19bf4`** (hardcoded in
  `GrowthzillaScripts.tsx`). See [[99 - Backlog/Findings & Tech Debt]].
- Config request may 401 on localhost; the `onError` handler still calls
  `tryInitBooker()` so booking can proceed.
- Redirect is a full-page navigation, not a Next.js route push.
