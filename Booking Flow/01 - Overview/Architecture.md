---
title: Architecture
tags: [barberlytics, booking-flow, overview, overview]
updated: 2026-07-20
type: overview
---

# Architecture

[[README|← Index]]

## 1. Stack

- **Framework:** TanStack Start (SSR) + React 19 + TanStack Router (file-based routes in `src/routes/`).
- **Data:** TanStack Query (`@tanstack/react-query`).
- **Styles:** inline styles with design tokens (`S` in booking-flow, `K` in the kiosk). Tokens are CSS variables with hex fallback, e.g. `S.blue1 = "var(--bl-primary-blue-1, #3165CC)"`, `S.yellow1 = "var(--bl-primary-yellow-1, #F0B669)"`. Enables per-business theming.
- **i18n:** custom system in `lib/i18n.tsx` (§5).
- **Site deploy:** Vercel (Node serverless SSR).

## 2. The two builds

### a) SSR site — `src/`
- `src/routes/__root.tsx` — wraps in `<LangProvider>`, `suppressHydrationWarning`.
- `src/routes/index.tsx` — Kiosk / Front Desk ([[Front Desk]]).
- `src/routes/front-desk.$code.tsx` — kiosk wrapper that decodes a `code` from the URL.
- `src/routes/book.$code.tsx` — direct link ([[Direct Link]]).
- `src/routes/my-appointments.tsx` — customer portal ([[Appointment Admin]]).
- `src/routes/example.tsx` — marketing/demo site (NOT translated); renders `BookingDesktop` + `BookingWidget`.

### b) Embeddable widget — `widget-embed/`
**IIFE** build (Vite `lib` mode) → a single `dist/barberlytics-widgets.js` (~414 KB / ~118 KB gzip), mounted in Shadow DOM. See [[Embedded Widget]].

### Relationship (manual copies)
`widget-embed/src/components/booking-flow.tsx` is a copy of `src/components/booking-flow.tsx`. **Only difference:** where the config comes from:
- **src/**: `const activeConfig = configOverride ?? DEFAULT_CONFIG;`
- **embed/**: `const cfg = useWidgetConfig(); const activeConfig = configOverride ?? cfg;`

After re-copying you must re-apply `useWidgetConfig` and rebuild:
```bash
npx tsc --noEmit
npx vite build -c widget-embed/vite.config.ts
```

## 3. Data layer — `src/lib/barberlytics.ts`

Single client for the private API. Detail in [[API Services Layer]].

- **Base URL:** `import.meta.env.VITE_API_URL ?? "https://appd.barberlytics.com"`.
  - Embed: Vite `define` fixes `VITE_API_URL = https://appd.barberlytics.com`.
  - Dev: `.env.local` (gitignored) → `http://localhost:9000`.
- **Two auth worlds:**
  1. **Business (booking):** `authenticate(config)` with `company_script` (uuid) → JWT + headers `Authorization / Profile / Company / Location / Timezone`.
  2. **Customer / Staff (OTP):** endpoints `/customer/*`, `/login`, `/verifylogin` with their own tokens.

## 4. Identity and config

```ts
type Config = { uuid: string; profile: string; timezone?: string };
```
- `uuid` = `company_script` (business). `profile` = profile, almost always `"8"`.
- `DEFAULT_CONFIG` (demo uuid) = dev/marketing fallback.
- The direct link and the kiosk encode the uuid in **base64url** for the URL (`encodeBookingCode` / `decodeCode`).

## 5. i18n

- `lib/i18n.tsx`: `useT()` → `t(key, vars?)`. **The English string IS the key**; without ES it falls back to English.
- Detects `navigator.language` ("es" → Spanish).
- `LangProvider` starts in `"en"` (SSR-safe) and switches on mount (avoids hydration mismatch).
- Translated: booking flow + kiosk + my-appointments. **NOT** `/example`.
- ES dictionary duplicated: `src/lib/i18n.tsx` and `widget-embed/src/lib/i18n.tsx`.

## 6. UTM tracking

Each surface injects `utmParams`:
- Embed: `utm_source:"website", utm_medium:"embed"` (or the ones from the URL).
- Direct: `utm_source:"direct_link", utm_medium:"link"`.
- Kiosk: `utm_source:"front_desk", utm_medium:"kiosk"`.
Sent to `createBooking` as `booking_utm_source/medium/campaign`.
