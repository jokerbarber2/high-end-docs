---
title: Gift Cards
tags: [barberlytics, website, pages, feature]
updated: 2026-07-20
type: feature
---

# Gift Cards

## Route
`/gift-cards` — `site/src/app/gift-cards/page.tsx` (client) + `gift-cards/layout.tsx` (metadata)

## Functional

### Description
Sells gift cards ($50 / $100 / $200) and lets visitors check an existing gift-card
balance. Both actions are handled by Growthzilla widgets, not a first-party checkout.

### Flows
1. Hero + a grid of three gift-card denominations.
2. **Buy Now** — clicking a card's `Buy Now` calls `window.gzPAYx.init("BIZ-FQ6E",
   "HIGH END BARBERSHOP - MORRISTOWN")` to open the Buy Now / Pay widget. See
   [[Buy Now Pay Widget]].
3. **Check Balance** — the button toggles the visibility of the
   `#giftcardwidgetholder` div, into which the Growthzilla gift-card widget (code
   `KBB`) was mounted on load. See [[Gift Card Widget]].

### Roles with access
Public visitor.

### Sub-features / actions
- Buy a gift card (opens Pay widget).
- Show/hide the gift-card balance widget.

## Technical

### Components
- `site/src/app/gift-cards/page.tsx`, `gift-cards/layout.tsx`.
- [[Header]].
- Relies on globals initialized by [[Growthzilla Scripts]]: `window.gzPAYx` and the
  `#giftcardwidgetholder` container.

### State & contexts
No React state. `Buy Now` calls `gzPAYx.init` in an `onClick`; `Check Balance`
toggles `holder.style.display` imperatively via `getElementById`.

### Endpoints consumed
`—` (Growthzilla widgets handle their own network).

### External dependencies
Growthzilla Buy Now / Pay widget (`gzpay.js`, code `BIZ-FQ6E`) and gift-card widget
(`gc.js`, code `KBB`) — mounted globally by [[Growthzilla Scripts]].

### Implementation notes
- The `Buy Now` handler re-calls `gzPAYx.init(...)` even though
  `GrowthzillaScripts` already called it once on script load — a redundant
  double-init. Flagged in [[99 - Backlog/Findings & Tech Debt]].
- Injects `OfferCatalog` JSON-LD for the three denominations.
- Balance widget content only appears if `gc.js` successfully mounted into
  `#giftcardwidgetholder`; the button just toggles that container's display.
