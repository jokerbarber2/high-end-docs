---
title: Embedded Widget
tags: [barberlytics, booking-flow, blocks, feature]
updated: 2026-07-20
type: feature
---

# Embedded Widget

[[README|← Index]] · [[Shared Core]]

## Route

`internal` — mounted via `<script>` + one or more `<div data-bl-widget>` on the business website. CDN: `https://cdn.barberlytics.com/widgets/v1/barberlytics-widgets.js`.

## Functional

### Description

The embeddable widget is the **self-contained version** of the booking system that a business embeds in its own website with a single `<script>`. It requires no dependency install: it bundles React, React Query and the whole flow into a single `.js`. It lives in `widget-embed/`.

It ships **two products** in the same bundle:
1. **Booking** — the full booking flow ([[Shared Core]]).
2. **Appointments** — the appointment management portal ([[Appointment Admin]]).

### Flows

**How a business integrates it** — paste a `<script>` once and one or more `<div>`s with `data-*` attributes:

```html
<div data-bl-widget="booking"
     data-uuid="a3907398-…"
     data-profile="8"
     data-timezone="America/Bogota"
     data-mode="floating"
     data-accent="#F0B669"
     data-primary="#3165CC"></div>

<script src="https://cdn.barberlytics.com/widgets/v1/barberlytics-widgets.js" async></script>
```

**Presentation modes**
- **Floating** (`BookingWidget`): fixed "Book now" button bottom-right. On click, a 420px drawer (95vw on mobile) slides in from the right with an overlay. Unmounts after the close animation (~320ms).
- **Inline** (`BookingDesktop`): centered two-column card (dark panel with copy + trust badges on the left, flow on the right), rendered inside the `<div>`.

**Host-site requirements**
- **HTTPS** required (fonts + fetch).
- **CSP** (if applicable): allow `script-src` of the CDN, `connect-src https://appd.barberlytics.com`, `style-src 'unsafe-inline'`, `font-src https://fonts.gstatic.com`, `img-src https:`.
- Do not put `transform`/`filter` on `<body>` (it would break the `position: fixed` floating button).

**Languages** — detects the browser language (ES/EN) automatically. See [[Architecture]] §5.

### Roles with access

No end-user login. The widget authenticates **as the business** via `authenticate(config)`, using the business `company_script` uuid and `profile "8"` (see [[Architecture]] §4). Any visitor on the business's website can book; there is no customer or staff authentication step. (Source: `widget-embed/src/components/booking-flow.tsx` + `useWidgetConfig`.)

### Sub-features / actions

`data-*` attributes:

| Attribute | Required | Description |
|---|---|---|
| `data-bl-widget` | ✅ | `"booking"` or `"appointments"`. |
| `data-uuid` | ✅ | business `company_script`. |
| `data-profile` | ✅ | profile (e.g. `"8"`). |
| `data-timezone` | — | IANA tz (default `America/Bogota`). |
| `data-mode` | — | `"floating"` or `"inline"` (default floating). |
| `data-accent` | — | accent/gold hex color. |
| `data-primary` | — | primary/blue hex color. |
| `data-home-url` | — | "Home"/"New booking" URL (appointments). |

**Visual customization:** `data-accent` and `data-primary` map to CSS variables (`--bl-primary-yellow-1`, `--bl-primary-blue-1`) scoped to the widget, so the business paints the widget with its brand without touching code.

---

## Technical

### Components

Folder and entry point — `widget-embed/` is an independent build. Entry: `src/embed.tsx`.

```
widget-embed/src/
  embed.tsx                 ← entry, window.Barberlytics API, auto-init
  widget-config.tsx         ← Config context (useWidgetConfig)
  components/
    booking-shells.tsx      ← BookingWidget (floating) / BookingDesktop (inline)
    booking-flow.tsx        ← COPY of the core (uses useWidgetConfig)
    my-appointments.tsx     ← customer portal (router-free, homeHref)
  lib/{barberlytics,i18n,my-bookings,countries,utils}.ts
  styles.css                ← imported ?inline
vite.config.ts              ← IIFE build
```

**Mount (Shadow DOM)** — `mountWidget(host, options, kind)` in `embed.tsx`:
1. `ensureFonts()` — injects a `<link>` of webfonts (Cormorant/Source Sans/Inter) into `<head>` **once** (idempotent by id `bl-widget-fonts`). Fonts must go in the host head, not in the shadow.
2. `host.attachShadow({ mode: "open" })` — isolates styles from the host site.
3. Injects `<style>` with `widgetCss` (CSS from `styles.css?inline`) + `themeCss(theme)`.
4. `themeCss` maps `accent`/`primary` to `:host{--bl-primary-yellow-1:…; --bl-primary-blue-1:…}`.
5. Mounts the React tree in a `<div>` inside the shadow:

```tsx
createRoot(mountPoint).render(
  <QueryClientProvider client={qc}>
    <LangProvider>
      <WidgetConfigProvider value={cfg}>
        {kind === "booking"
          ? (mode === "inline" ? <BookingDesktop/> : <BookingWidget/>)
          : <MyAppointments homeHref={homeHref}/>}
      </WidgetConfigProvider>
    </LangProvider>
  </QueryClientProvider>
);
```

### State & contexts

**Config: `WidgetConfigProvider` / `useWidgetConfig`** — `widget-config.tsx` defines a `Context<Config>`. `embed.tsx` builds:
```ts
const cfg: Config = { uuid, profile: profile ?? "8", timezone };
```
and injects it. The copied components read it with `useWidgetConfig()` — **this is the difference from `src/`**, which uses `DEFAULT_CONFIG` (see [[Architecture]] §2).

### Endpoints consumed

The same as the [[Shared Core]] via [[API Services Layer]] (group A). The appointments portal uses group B (customer/OTP).

### External dependencies

- Bundled into the IIFE: React, React Query, the full booking + appointments flows, and CSS.
- Webfonts: Cormorant / Source Sans / Inter (loaded from `https://fonts.gstatic.com`).
- CDN hosting (Cloudflare R2 recommended).

### Implementation notes

**Public API `window.Barberlytics`**
- `renderBooking(target, options)` — mounts the flow (target = element or selector).
- `renderAppointments(target, options)` — mounts the portal.
- `version` — `"1.0.0"`.

**Auto-init** — `autoInit()` iterates `document.querySelectorAll("[data-bl-widget]")`, reads attributes with `optionsFromEl()` (fallbacks `profile:"8"`, `mode:"floating"`, tz `America/Bogota`), marks `data-bl-mounted` to avoid duplication, and calls `mountWidget`. Runs on `DOMContentLoaded` or immediately if the DOM is already ready.

**Build — `vite.config.ts`**
```ts
build.lib = { entry: "src/embed.tsx", formats: ["iife"], name: "Barberlytics",
              fileName: () => "barberlytics-widgets.js" }
build.cssCodeSplit = false        // CSS inline inside the JS
define["import.meta.env.VITE_API_URL"] = "https://appd.barberlytics.com"
define["process.env.NODE_ENV"] = "production"
output.banner = "window.process||(window.process={env:{NODE_ENV:'production'}});"
```
- Single IIFE file with React + React Query + both flows + CSS.
- `process` shim (banner) for libraries that read `process.env`.
- **Current size:** ~414 KB / ~118 KB gzip.
- **Build:** `npx vite build -c widget-embed/vite.config.ts` → `widget-embed/dist/barberlytics-widgets.js`.

**Deploy (DEPLOY.md)** — versioned CDN (Cloudflare R2 recommended):
```
https://cdn.barberlytics.com/widgets/v1/barberlytics-widgets.js
Cache-Control: public, max-age=31536000, immutable
Access-Control-Allow-Origin: *
```
Versioned path (`/v1/`) → if there are changes, `/v2/` is published.

**Relationship with `src/`** — `booking-flow.tsx` and `my-appointments.tsx` are **copies** of the ones in `src/` (except for `useWidgetConfig`). Sync on every change and rebuild. The embedded `my-appointments.tsx` is **router-free**: it uses `homeHref` instead of `<Link>` and a dynamic logo from the company session.
