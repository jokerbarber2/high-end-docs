---
title: Blocks
tags: [barberlytics, booking-flow, blocks, index]
updated: 2026-07-20
type: index
---

# Blocks

The four surfaces the booking system ships. Three of them ([[Embedded Widget]], [[Direct Link]], [[Front Desk]]) reuse the same [[Shared Core|`BookingFlow`]] engine; the [[Appointment Admin]] is a separate customer-OTP flow.

| Feature | Route | Link |
|---|---|---|
| Embedded Widget | `<script>` + `data-bl-widget` on the business website | [[Embedded Widget]] |
| Direct Link | `/book/{code}` | [[Direct Link]] |
| Appointment Admin | `/my-appointments` and `appointments` widget | [[Appointment Admin]] |
| Front Desk | `/` and `/front-desk/{code}` (kiosk) | [[Front Desk]] |

## Cross-cutting notes

- Only the container and the props change across booking surfaces (`configOverride`, `initialPhone`, `onBooked`, `utmParams`) — see [[Shared Core]].
- Network calls are centralized in [[API Services Layer]] (`barberlytics.ts`).
