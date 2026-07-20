---
title: Buy Now Pay Widget
tags: [barberlytics, website, integrations, feature]
updated: 2026-07-20
type: feature
---

# Buy Now / Pay Widget

## Route
`internal` — surfaced on [[Gift Cards]] (`/gift-cards`); loaded by [[Growthzilla Scripts]]

## Functional

### Description
Growthzilla's Buy Now / Pay widget (`window.gzPAYx`), used on the Gift Cards page to
purchase a gift card. Opens Growthzilla's payment flow for the configured business.

### Flows
1. `gzpay.js` loads (`window.gzPAYx`) and, on load, runs
   `gzPAYx.init("BIZ-FQ6E", "HIGH END BARBERSHOP - MORRISTOWN")`.
2. On the Gift Cards page, each denomination's **Buy Now** button's `onClick` also
   calls `window.gzPAYx.init("BIZ-FQ6E", "HIGH END BARBERSHOP - MORRISTOWN")` to open
   the pay flow.

### Roles with access
Public visitor.

### Sub-features / actions
- Purchase a gift card ($50 / $100 / $200 tiers on the page).

## Technical

### Components
[[Growthzilla Scripts]] (loads/init); [[Gift Cards]] page (Buy Now buttons).

### State & contexts
No React state; `init` is invoked directly in the button `onClick`.

### Endpoints consumed
External Growthzilla: `GET https://widgets.growthzilla.com/pay/gzpay.js` (+ the
widget's own payment calls).

### External dependencies
Growthzilla Buy Now / Pay widget (`widgets.growthzilla.com`).

### Implementation notes
- **Hardcoded pay code `"BIZ-FQ6E"`** and display name
  `"HIGH END BARBERSHOP - MORRISTOWN"` in both `GrowthzillaScripts.tsx` and the
  Gift Cards page. See [[99 - Backlog/Findings & Tech Debt]].
- `init` is called twice for the same widget (once on script load, again on each Buy
  Now click) — redundant but harmless.
- The specific gift-card denomination clicked is not passed to `init`; the widget
  presumably handles amount selection itself.
