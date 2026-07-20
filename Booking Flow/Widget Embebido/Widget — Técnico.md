---
title: Widget Embebido — Técnico
tags: [barberlytics, booking-flow, widget, embed, tecnico]
updated: 2026-07-18
---

# Widget Embebido — Técnico

[[Booking Flow (Índice)|← Índice]] · Funcional: [[Widget — Funcional]]

## Carpeta y entry point

`widget-embed/` — build independiente. Entry: `src/embed.tsx`.

```
widget-embed/src/
  embed.tsx                 ← entry, API window.Barberlytics, auto-init
  widget-config.tsx         ← contexto de Config (useWidgetConfig)
  components/
    booking-shells.tsx      ← BookingWidget (floating) / BookingDesktop (inline)
    booking-flow.tsx        ← COPIA del núcleo (usa useWidgetConfig)
    my-appointments.tsx     ← portal cliente (router-free, homeHref)
  lib/{barberlytics,i18n,my-bookings,countries,utils}.ts
  styles.css                ← importado ?inline
vite.config.ts              ← build IIFE
```

## Montaje (Shadow DOM)

`mountWidget(host, options, kind)` en `embed.tsx`:
1. `ensureFonts()` — inyecta `<link>` de webfonts (Cormorant/Source Sans/Inter) en `<head>` **una vez** (idempotente por id `bl-widget-fonts`). Las fuentes deben ir en el head del host, no en el shadow.
2. `host.attachShadow({ mode: "open" })` — aísla estilos del sitio anfitrión.
3. Inyecta `<style>` con `widgetCss` (CSS de `styles.css?inline`) + `themeCss(theme)`.
4. `themeCss` mapea `accent`/`primary` a `:host{--bl-primary-yellow-1:…; --bl-primary-blue-1:…}`.
5. Monta el árbol React en un `<div>` dentro del shadow:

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

## Config: `WidgetConfigProvider` / `useWidgetConfig`

`widget-config.tsx` define un `Context<Config>`. `embed.tsx` construye:
```ts
const cfg: Config = { uuid, profile: profile ?? "8", timezone };
```
y lo inyecta. Los componentes copiados lo leen con `useWidgetConfig()` — **esta es la diferencia con `src/`**, que usa `DEFAULT_CONFIG` (ver [[00 - Arquitectura General]] §2).

## API pública `window.Barberlytics`

- `renderBooking(target, options)` — monta el flujo (target = elemento o selector).
- `renderAppointments(target, options)` — monta el portal.
- `version` — `"1.0.0"`.

### Auto-init
`autoInit()` recorre `document.querySelectorAll("[data-bl-widget]")`, lee atributos con `optionsFromEl()` (fallbacks `profile:"8"`, `mode:"floating"`, tz `America/Bogota`), marca `data-bl-mounted` para no duplicar, y llama `mountWidget`. Corre en `DOMContentLoaded` o de inmediato si el DOM ya está listo.

## Build — `vite.config.ts`

```ts
build.lib = { entry: "src/embed.tsx", formats: ["iife"], name: "Barberlytics",
              fileName: () => "barberlytics-widgets.js" }
build.cssCodeSplit = false        // CSS inline dentro del JS
define["import.meta.env.VITE_API_URL"] = "https://appd.barberlytics.com"
define["process.env.NODE_ENV"] = "production"
output.banner = "window.process||(window.process={env:{NODE_ENV:'production'}});"
```
- Un solo archivo IIFE con React + React Query + ambos flujos + CSS.
- Shim de `process` (banner) para librerías que leen `process.env`.
- **Tamaño actual:** ~414 KB / ~118 KB gzip.
- **Build:** `npx vite build -c widget-embed/vite.config.ts` → `widget-embed/dist/barberlytics-widgets.js`.

## Deploy (DEPLOY.md)

CDN versionado (Cloudflare R2 recomendado):
```
https://cdn.barberlytics.com/widgets/v1/barberlytics-widgets.js
Cache-Control: public, max-age=31536000, immutable
Access-Control-Allow-Origin: *
```
Ruta versionada (`/v1/`) → si hay cambios se publica `/v2/`.

## Servicios que consume

Los mismos del [[Núcleo Compartido]] vía [[Referencia - Capa de Servicios API]] (grupo A). El portal appointments usa el grupo B (cliente/OTP).

## Relación con `src/`

`booking-flow.tsx` y `my-appointments.tsx` son **copias** de las de `src/` (salvo `useWidgetConfig`). Sincronizar en cada cambio y rebuild. `my-appointments.tsx` embebido es **router-free**: usa `homeHref` en vez de `<Link>` y logo dinámico desde la sesión de compañía.
