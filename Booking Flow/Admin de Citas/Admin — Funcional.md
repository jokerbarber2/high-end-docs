---
title: Admin de Citas (My Appointments) — Funcional
tags: [barberlytics, booking-flow, my-appointments, admin, funcional]
updated: 2026-07-18
---

# Admin de Citas (My Appointments) — Funcional

[[Booking Flow (Índice)|← Índice]] · Técnico: [[Admin — Técnico]]

## Qué es

El **portal del cliente** para gestionar sus propias reservas: ver próximas citas, revisar historial, **cancelar** y **reagendar**. Es la única superficie que **no** usa el [[Núcleo Compartido|BookingFlow]]; tiene su propio flujo de login por OTP y su propia UI de gestión.

Se ofrece en dos formas:
- **Ruta del sitio:** `/my-appointments`.
- **Widget embebido:** `data-bl-widget="appointments"` ([[Widget — Funcional]]).

## Flujo (máquina de estados)

```
phone ──► company* ──► otp ──► logged
```
`*` company sólo si el teléfono está registrado en **varias** empresas; si hay una, se salta.

1. **phone** — el cliente ingresa su teléfono (selector de país). Busca en qué empresas está registrado.
2. **company** — si pertenece a varias, elige una.
3. **otp** — ingresa el código de 6 dígitos recibido por SMS. Opción **"Resend code"**.
4. **logged** — dashboard autenticado.

La sesión se **persiste** (localStorage), así que al volver el cliente entra directo a `logged` sin repetir OTP hasta que cierre sesión.

## Dashboard (logged)

Las citas se agrupan en tres secciones:
- **Upcoming** — próximas (no COMPLETED/NO_SHOW/CANCELLED). **Refresca cada 30s**.
- **Past** — completadas o sin asistencia.
- **Cancelled** — sólo si hay canceladas.

Cada tarjeta muestra: servicio (icono + nombre), fecha + hora inicio/fin, barbero, sede y estado.

## Acciones sobre una cita próxima

- **Reschedule** — abre un modal: elige **fecha** (14 días) → carga **disponibilidad** del mismo barbero/servicio → elige **hora** → confirma. Mantiene barbero y servicio originales.
- **Cancel** — cancela directamente (con spinner mientras procesa).

> El frontend **no** valida reglas de antelación para cancelar/reagendar; esas reglas las aplica el backend (devuelve error si no procede).

Las citas **pasadas/canceladas** son de sólo lectura.

## Idiomas

ES/EN por navegador. Cadenas típicas: "My appointments", "Upcoming", "Reschedule", "Confirm new time", "Sign out".
