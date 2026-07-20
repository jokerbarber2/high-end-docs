---
title: Front Desk (Kiosco) — Técnico
tags: [barberlytics, booking-flow, front-desk, kiosco, tecnico]
updated: 2026-07-18
---

# Front Desk (Kiosco) — Técnico

[[Booking Flow (Índice)|← Índice]] · Funcional: [[Front Desk — Funcional]]

## Archivos

- `src/routes/index.tsx` (~700 líneas) — componente `FrontDesk` (acepta `configOverride`).
- `src/routes/front-desk.$code.tsx` — wrapper que decodifica `{code}` (base64url → UUID), valida formato, autentica y renderiza `<FrontDesk configOverride={config} />`. Usa `profile:"8"` fijo.

## Máquina de estados (`step`)

```
staff-login → staff-otp → phone → { welcome | checkin-select | no-appointment | booking
                                     | waitlist-service → waitlist-barber → waitlist-confirm → waitlist-success }
                                   → checked-in
```

## Estado (`useState`)

`staffSession`, `staffPhone`, `staffCountryCode`, `staffOtp`, `step`, `countryCode`, `phoneNumber` (cliente), `customerResult`, `pendingBookings`, `selectedBooking`, `selectedService`, `waitlistBarber`, `waitlistAhead`, `error`.

## Sesión del staff

- `saveKioskSession` / `loadKioskSession` / `clearKioskSession` → localStorage `bl-kiosk-session` (incluye `storedAt`).
- Fallback: `loadBarberlyticsCookieSession()` lee cookies `bl_token`, `bl_user`, `bl_company`, `bl_profile`, `bl_locations`, etc. (SSO con la plataforma principal).
- Ubicación activa: `staffSession.locations[0].location_id`.
- Expiración: las APIs de kiosk devuelven `action:"closeSession"` → se lanza `"SESSION_EXPIRED"` → `logout()`.

## Mutations / Queries

| Nombre | Función API | Efecto |
|---|---|---|
| `staffSendOtpMut` | `staffSendOTP(phone)` | → `staff-otp`. |
| `staffVerifyMut` | `staffVerifyOTP(phone, otp, companyId)` | `saveKioskSession` + → `phone`. |
| `lookupMut` | `kioskCustomerBookings(staff, phone, loc)` | ramifica welcome / checkin-select / no-appointment / booking. Filtra `booking_state === "PENDING"`. |
| `checkinMut` | `kioskCheckin(staff, bookingId, loc)` | → `checked-in`; error `SESSION_EXPIRED` → logout. |
| `servicesQ` (useQuery) | `checkAvailability` | lista servicios/barberos para waitlist. |
| `waitlistMut` | `addToWaitlist(widgetSession, loc, body)` | → `waitlist-success` (guarda `waitlistAhead`). |
| `afterBookingLookup` | `kioskCustomerBookings` | recarga citas tras un walk-in de hoy. |
| `sessionQ` (useQuery) | `authenticate(activeConfig)` | info de compañía (`time_format`, etc.). |

## Walk-in: props al núcleo

```tsx
<BookingFlow
  onClose={resetCustomer}          // vuelve a "phone"
  initialPhone={phone}             // salta el paso phone
  onBooked={handleBooked}          // recarga citas si reservó hoy
  configOverride={activeConfig}
  utmParams={{ utm_source:"front_desk", utm_medium:"kiosk", utm_campaign:null }}
/>
```

## `index.tsx` vs `front-desk.$code.tsx`

| | `index.tsx` (`/`) | `front-desk.$code.tsx` (`/front-desk/{code}`) |
|---|---|---|
| Config | `DEFAULT_CONFIG` (o `configOverride`) | decodifica UUID del `code`, `profile:"8"` |
| Rol | componente `FrontDesk` reutilizable | wrapper: valida code, autentica, monta `FrontDesk` |
| Pantallas de error | — | "Invalid link" / "Unavailable" / spinner |

## Servicios que consume

Grupo C (staff/kiosco) de [[Referencia - Capa de Servicios API]]: `staffSendOTP`, `staffVerifyOTP`, `kioskCustomerBookings`, `kioskCheckin`, + `saveKioskSession/loadKioskSession/clearKioskSession/loadBarberlyticsCookieSession`. Grupo A para el walk-in: `authenticate`, `checkAvailability`, `addToWaitlist` (+ todo lo del [[Núcleo Compartido]]).

## i18n

Todo con `useT()`. Formato de hora respeta `staffSession.formatHour` o `company.time_format`.
