---
title: Gift Card Widget
tags: [barberlytics, website, integrations, feature]
updated: 2026-07-20
type: feature
---

# Gift Card Widget

## Route
`internal` — surfaced on [[Gift Cards]] (`/gift-cards`); loaded by [[Growthzilla Scripts]]

## Functional

### Description
Growthzilla's gift-card **balance** widget. It lets a visitor look up the remaining
balance of an existing gift card. (Purchasing a new gift card is handled separately
by the [[Buy Now Pay Widget]].)

### Flows
1. `gc.js` loads (`window.GZGC`) and, on load, runs
   `GZGC.init("giftcardwidgetholder", "KBB", { overlayModal: true, defaultButton: false })`
   — mounting the widget into the `#giftcardwidgetholder` container that lives on the
   Gift Cards page.
2. On the Gift Cards page, the **Check Balance** button toggles the visibility of
   `#giftcardwidgetholder` (`display: none` ↔ `block`).

### Roles with access
Public visitor.

### Sub-features / actions
- Check a gift-card balance.

## Technical

### Components
[[Growthzilla Scripts]] (loads/init); [[Gift Cards]] page (`#giftcardwidgetholder`
container + toggle button).

### State & contexts
No React state; the page toggles the holder element imperatively.

### Endpoints consumed
External Growthzilla: `GET https://widgets.growthzilla.com/gc/gc.js` (+ the widget's
own calls).

### External dependencies
Growthzilla gift-card widget (`widgets.growthzilla.com`).

### Implementation notes
- **Hardcoded code `"KBB"`** and holder id `"giftcardwidgetholder"` in
  `GrowthzillaScripts.tsx`. See [[99 - Backlog/Findings & Tech Debt]].
- `init` only runs if `window.GZGC` is defined on load; if the script fails, the
  Check Balance button toggles an empty container.
