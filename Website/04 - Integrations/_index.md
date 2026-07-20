---
title: "04 - Integrations"
tags: [barberlytics, website, integrations, index]
updated: 2026-07-20
type: index
---

# 04 - Integrations

All commerce on the site is delegated to external **Growthzilla** widgets. There is
no first-party backend. Every widget is loaded and initialized by
[[Growthzilla Scripts]] (`site/src/components/GrowthzillaScripts.tsx`); these docs
describe each integration's URLs, codes/IDs, and initialization.

## Index

| Integration | Widget script | Code / ID | Doc |
|-------------|---------------|-----------|-----|
| Growthzilla Booking | `gzbooker.js` (+ config JSONP) | businessId `c4f7c0d3-…` | [[Growthzilla Booking]] |
| Gift Card Widget | `gc.js` | code `KBB` | [[Gift Card Widget]] |
| Buy Now / Pay Widget | `gzpay.js` | code `BIZ-FQ6E` | [[Buy Now Pay Widget]] |

## Cross-cutting notes

- All three scripts are `next/script` with `strategy="afterInteractive"`, mounted
  once via the root layout. See [[Growthzilla Scripts]] for the exact tags.
- Growthzilla is the same booking provider used by the Barberlytics product's
  Booking Flow; on this marketing site it is embedded purely as a customer widget.
- The footer contact form is a separate integration (`formsubmit.co`) documented on
  [[Footer]], not here.
