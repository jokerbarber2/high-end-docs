---
title: Booking Flow — Índice
tags: [barberlytics, booking-flow, moc, indice]
updated: 2026-07-18
---

# Booking Flow — Índice del proyecto

Proyecto del sistema de reservas Barberlytics. Código en
`/Users/jokerbusta/Documents/Proyects/barberlytics/widget`.

Es un **monorepo con dos builds** que comparten el mismo motor:
1. **Sitio TanStack Start (SSR)** — `src/`: kiosco, link directo, my-appointments, sitio demo.
2. **Widget embebible (IIFE)** — `widget-embed/`: un `.js` que los negocios insertan.

> ⚠️ **Mantenimiento:** `src/components/booking-flow.tsx` y `widget-embed/src/components/booking-flow.tsx` son **copias manuales**. Todo cambio va en **ambos** + rebuild del embed. Igual con `i18n.tsx` y `my-appointments.tsx`.

## Base transversal

- [[00 - Arquitectura General]] — stack, builds, capa de datos, i18n, UTM.
- [[Núcleo Compartido]] — el motor `BookingFlow` que consumen todos los bloques.
- [[Referencia - Capa de Servicios API]] — cada función de `barberlytics.ts` y su endpoint.

## Bloques

| Bloque | Funcional | Técnico | Superficie |
|---|---|---|---|
| Widget embebido | [[Widget — Funcional]] | [[Widget — Técnico]] | `<script>` + `data-bl-widget` en la web del negocio |
| Booking directo | [[Directo — Funcional]] | [[Directo — Técnico]] | `/book/{code}` |
| Admin de citas | [[Admin — Funcional]] | [[Admin — Técnico]] | `/my-appointments` y widget `appointments` |
| Front Desk | [[Front Desk — Funcional]] | [[Front Desk — Técnico]] | `/` y `/front-desk/{code}` (kiosco) |

## Mapa rápido: superficie → motor

Todos los bloques de reserva usan el mismo [[Núcleo Compartido|`BookingFlow`]]; sólo cambian el **contenedor** y las **props** (`configOverride`, `initialPhone`, `onBooked`, `utmParams`). El **Admin de citas** es un flujo aparte (OTP de cliente + gestión), no usa `BookingFlow`.
