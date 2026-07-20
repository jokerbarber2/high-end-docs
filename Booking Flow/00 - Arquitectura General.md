---
title: Arquitectura General
tags: [barberlytics, booking-flow, arquitectura]
updated: 2026-07-18
---

# Arquitectura General

[[Booking Flow (Índice)|← Índice]]

## 1. Stack

- **Framework:** TanStack Start (SSR) + React 19 + TanStack Router (rutas file-based en `src/routes/`).
- **Datos:** TanStack Query (`@tanstack/react-query`).
- **Estilos:** inline styles con design tokens (`S` en booking-flow, `K` en el kiosco). Los tokens son variables CSS con fallback hex, p.ej. `S.blue1 = "var(--bl-primary-blue-1, #3165CC)"`, `S.yellow1 = "var(--bl-primary-yellow-1, #F0B669)"`. Habilita theming por negocio.
- **i18n:** sistema propio en `lib/i18n.tsx` (§5).
- **Deploy del sitio:** Vercel (Node serverless SSR).

## 2. Los dos builds

### a) Sitio SSR — `src/`
- `src/routes/__root.tsx` — envuelve en `<LangProvider>`, `suppressHydrationWarning`.
- `src/routes/index.tsx` — Kiosco / Front Desk ([[Front Desk — Técnico]]).
- `src/routes/front-desk.$code.tsx` — wrapper del kiosco que decodifica un `code` de la URL.
- `src/routes/book.$code.tsx` — link directo ([[Directo — Técnico]]).
- `src/routes/my-appointments.tsx` — portal del cliente ([[Admin — Técnico]]).
- `src/routes/example.tsx` — sitio de marketing/demo (NO traducido); renderiza `BookingDesktop` + `BookingWidget`.

### b) Widget embebible — `widget-embed/`
Build **IIFE** (Vite `lib` mode) → un solo `dist/barberlytics-widgets.js` (~414 KB / ~118 KB gzip), montado en Shadow DOM. Ver [[Widget — Técnico]].

### Relación (copias manuales)
`widget-embed/src/components/booking-flow.tsx` es copia de `src/components/booking-flow.tsx`. **Única diferencia:** de dónde sale la config:
- **src/**: `const activeConfig = configOverride ?? DEFAULT_CONFIG;`
- **embed/**: `const cfg = useWidgetConfig(); const activeConfig = configOverride ?? cfg;`

Tras re-copiar hay que re-aplicar `useWidgetConfig` y reconstruir:
```bash
npx tsc --noEmit
npx vite build -c widget-embed/vite.config.ts
```

## 3. Capa de datos — `src/lib/barberlytics.ts`

Cliente único de la API privada. Detalle en [[Referencia - Capa de Servicios API]].

- **Base URL:** `import.meta.env.VITE_API_URL ?? "https://appd.barberlytics.com"`.
  - Embed: Vite `define` fija `VITE_API_URL = https://appd.barberlytics.com`.
  - Dev: `.env.local` (gitignored) → `http://localhost:9000`.
- **Dos mundos de auth:**
  1. **Negocio (booking):** `authenticate(config)` con `company_script` (uuid) → JWT + headers `Authorization / Profile / Company / Location / Timezone`.
  2. **Cliente / Staff (OTP):** endpoints `/customer/*`, `/login`, `/verifylogin` con tokens propios.

## 4. Identidad y config

```ts
type Config = { uuid: string; profile: string; timezone?: string };
```
- `uuid` = `company_script` (negocio). `profile` = perfil, casi siempre `"8"`.
- `DEFAULT_CONFIG` (uuid demo) = fallback dev/marketing.
- El link directo y el kiosco codifican el uuid en **base64url** para la URL (`encodeBookingCode` / `decodeCode`).

## 5. i18n

- `lib/i18n.tsx`: `useT()` → `t(key, vars?)`. **La cadena inglesa ES la clave**; sin ES cae a inglés.
- Detecta `navigator.language` ("es" → español).
- `LangProvider` arranca en `"en"` (SSR-safe) y cambia al montar (evita hydration mismatch).
- Traducido: booking flow + kiosco + my-appointments. **NO** `/example`.
- Diccionario ES duplicado: `src/lib/i18n.tsx` y `widget-embed/src/lib/i18n.tsx`.

## 6. UTM tracking

Cada superficie inyecta `utmParams`:
- Embed: `utm_source:"website", utm_medium:"embed"` (o los de la URL).
- Directo: `utm_source:"direct_link", utm_medium:"link"`.
- Kiosco: `utm_source:"front_desk", utm_medium:"kiosk"`.
Se envían a `createBooking` como `booking_utm_source/medium/campaign`.
