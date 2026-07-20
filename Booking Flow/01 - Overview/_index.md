---
title: Overview
tags: [barberlytics, booking-flow, overview, index]
updated: 2026-07-20
type: index
---

# Overview

Cross-cutting base of the Booking Flow area: how the project is built, the engine that
every block reuses, and the network layer they all consume.

| Doc | Purpose | Link |
|---|---|---|
| Architecture | Stack, the two builds, data layer, i18n, UTM. | [[Architecture]] |
| Shared Core | The `BookingFlow` engine consumed by all blocks. | [[Shared Core]] |
| API Services Layer | Every function in `barberlytics.ts` and its endpoint. | [[API Services Layer]] |

## Cross-cutting notes

- Code paths are relative to the widget repo: `/Users/jokerbusta/Documents/Proyects/barberlytics/widget`.
- `src/components/booking-flow.tsx` and its `widget-embed/` copy must stay in sync (see the [[README]] maintenance warning).
