---
title: Front Desk (Kiosco) — Funcional
tags: [barberlytics, booking-flow, front-desk, kiosco, funcional]
updated: 2026-07-18
---

# Front Desk (Kiosco) — Funcional

[[Booking Flow (Índice)|← Índice]] · Técnico: [[Front Desk — Técnico]]

## Qué es

Un **kiosco de recepción** (pensado para iPad/pantalla táctil en el local) donde el staff, tras autenticarse, registra el **check-in** de clientes que llegan, y —si no tienen cita— les ayuda a **reservar** o los mete a **lista de espera** (walk-in). Reutiliza el [[Núcleo Compartido|BookingFlow]] embebido para el walk-in.

Dos entradas:
- `/` — kiosco con `DEFAULT_CONFIG`.
- `/front-desk/{code}` — mismo kiosco, con el negocio codificado en la URL (base64url del `company_script`).

## Flujo completo

### Fase 1 — Login del staff
1. **staff-login** — el recepcionista ingresa su teléfono (selector de país) y pide OTP. Si ya hay sesión previa válida, puede entrar con "Login with Barberlytics".
2. **staff-otp** — código de 6 dígitos (con "Resend"). Al validar, se obtiene la `StaffSession` y se **persiste** (localStorage). La ubicación activa = primera del staff.

### Fase 2 — Identificar al cliente
3. **phone** — el staff ingresa el teléfono del **cliente** y pulsa "Check in". El sistema busca al cliente y sus citas del día.

Según el resultado:
- Cliente **bloqueado** → error "This customer is blocked".
- **1 cita** pendiente → pantalla **welcome** con el detalle.
- **Varias** citas → **checkin-select** (elegir cuál).
- **Sin** citas / cliente inexistente → **no-appointment**.

### Fase 3 — Check-in
4. **welcome / checkin-select** — muestra Location · Service · Barber · Date & Time. Botón **"Check in"** marca la cita como presente.
5. **checked-in** — confirmación "We will attend to you very soon" + volver al inicio.

### Fase 4 — Sin cita (walk-in)
6. **no-appointment** — dos caminos:
   - **Book an appointment** → abre el [[Núcleo Compartido|BookingFlow]] embebido con el teléfono ya cargado (salta el paso phone). Al reservar hoy, recarga las citas del cliente.
   - **Join the waitlist** → elegir **servicio** → **barbero** → **confirmar** → **waitlist-success** (muestra cuántas personas hay por delante).

## Sesión y expiración

- La sesión del staff persiste entre recargas (localStorage) y puede caer de cookies de la plataforma principal (SSO).
- Si el backend responde `closeSession` (token vencido), el kiosco hace **logout** automático y vuelve a `staff-login`.
- **Logout** manual limpia la sesión y resetea.

## Extras de UI

- Botón de **pantalla completa** (oculto en iPad).
- Todo el kiosco está **traducido** ES/EN.
