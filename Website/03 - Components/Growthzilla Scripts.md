---
title: Growthzilla Scripts
tags: [barberlytics, website, components, feature]
updated: 2026-07-20
type: feature
---

# Growthzilla Scripts

## Route
`internal` — `site/src/components/GrowthzillaScripts.tsx` (client component, mounted once in root layout)

## Functional

### Description
The single integration point for all third-party Growthzilla widgets. Loads four
`next/script` tags (`strategy="afterInteractive"`), wires up global click delegation
for booking, and initializes the gift-card and pay widgets. It is the backbone of
[[Growthzilla Booking]], [[Gift Card Widget]], and [[Buy Now Pay Widget]].

### The four scripts
| Script id | `src` | Purpose | Init |
|-----------|-------|---------|------|
| `gz-booker` | `https://book.appt.cm/js/gzbooker.js` | Booking modal engine (`window.GZBOOKER`) | `GZBOOKER.init(...)` on demand |
| `gz-config` | `https://book.appt.cm/remote/api/booking/config/<BUSINESS_ID>?callback=GZBOOKER.configure` | JSONP business config | `onLoad`/`onError` → `tryInitBooker()` |
| `gz-gc` | `https://widgets.growthzilla.com/gc/gc.js` | Gift-card balance widget (`window.GZGC`) | `onLoad` → `GZGC.init("giftcardwidgetholder", "KBB", {...})` |
| `gz-pay` | `https://widgets.growthzilla.com/pay/gzpay.js` | Buy Now / Pay widget (`window.gzPAYx`) | `onLoad` → `gzPAYx.init("BIZ-FQ6E", "HIGH END BARBERSHOP - MORRISTOWN")` |

### Booking flow
1. `tryInitBooker()` calls `GZBOOKER.init({ businessId, disableDefaultButton: true,
   bookingCallback })` once (guarded by a `bookerReady` ref). `disableDefaultButton`
   suppresses Growthzilla's own floating button so the site controls the CTA.
2. A single `click` listener on `document` uses event delegation:
   `e.target.closest("[data-gz-book]")`. Any element with `data-gz-book` anywhere on
   the site opens the booker (no per-button wiring / no MutationObserver needed).
3. `openBooker()` calls `tryInitBooker()` then `GZBOOKER.show()`. If the widget
   hasn't loaded yet, it **polls up to 40 times every 250 ms (~10 s)** before giving up.
4. On a completed booking, `bookingCallback` runs
   `window.location.href = "/thank-you"` → [[Thank You]].

### Roles with access
Public visitor.

### Sub-features / actions
- Open the booking modal from any `[data-gz-book]` element.
- Mount the gift-card balance widget into `#giftcardwidgetholder`.
- Initialize the pay widget global for gift-card purchase.

## Technical

### Components
`site/src/components/GrowthzillaScripts.tsx`. Declares `window.GZBOOKER`,
`window.GZGC`, `window.gzPAYx` on the global `Window` interface.

### State & contexts
- `bookerReady` (`useRef`) — one-time init guard.
- `tryInitBooker` (`useCallback`).
- `useEffect` — attaches/removes the document click listener; `cancelled` flag stops
  the retry loop on unmount.

### Endpoints consumed
Growthzilla hosts only (client-side): `book.appt.cm`, `widgets.growthzilla.com`. No
first-party API.

### External dependencies
Growthzilla booking, gift-card, and pay widgets.

### Implementation notes
- **Hardcoded IDs:** `BUSINESS_ID = "c4f7c0d3-9bde-44bf-97b1-617296f19bf4"`,
  gift-card code `"KBB"`, pay code `"BIZ-FQ6E"`, business display name
  `"HIGH END BARBERSHOP - MORRISTOWN"`. All in this file. See
  [[99 - Backlog/Findings & Tech Debt]].
- The `gz-config` `onError` handler still calls `tryInitBooker()` — the comment notes
  the config endpoint may return 401 on localhost.
- The pay widget is also re-initialized on the [[Gift Cards]] page's Buy Now click
  (redundant with this component's `onLoad` init).
