---
title: Booking Flow — Index
tags: [barberlytics, booking-flow, index, moc]
updated: 2026-07-20
type: moc
---

# Booking Flow — Project Index

Barberlytics booking system project. Code in
`/Users/jokerbusta/Documents/Proyects/barberlytics/widget`.

It is a **monorepo with two builds** that share the same engine:
1. **TanStack Start site (SSR)** — `src/`: kiosk, direct link, my-appointments, demo site.
2. **Embeddable widget (IIFE)** — `widget-embed/`: a single `.js` that businesses embed.

> [!warning] Maintenance
> `src/components/booking-flow.tsx` and `widget-embed/src/components/booking-flow.tsx` are **manual copies**. Every change goes into **both** + rebuild of the embed. Same for `i18n.tsx` and `my-appointments.tsx`.

## Cross-cutting base

- [[Architecture]] — stack, builds, data layer, i18n, UTM.
- [[Shared Core]] — the `BookingFlow` engine that every block consumes.
- [[API Services Layer]] — each function in `barberlytics.ts` and its endpoint.

## Blocks

| Block | Doc | Surface |
|---|---|---|
| Embedded Widget | [[Embedded Widget]] | `<script>` + `data-bl-widget` on the business website |
| Direct Link | [[Direct Link]] | `/book/{code}` |
| Appointment Admin | [[Appointment Admin]] | `/my-appointments` and `appointments` widget |
| Front Desk | [[Front Desk]] | `/` and `/front-desk/{code}` (kiosk) |

## Quick map: surface → engine

Every booking block uses the same [[Shared Core|`BookingFlow`]]; only the **container** and the **props** change (`configOverride`, `initialPhone`, `onBooked`, `utmParams`). The **Appointment Admin** is a separate flow (customer OTP + management), it does not use `BookingFlow`.
