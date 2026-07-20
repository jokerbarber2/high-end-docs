---
title: Admin de Citas (My Appointments) — Técnico
tags: [barberlytics, booking-flow, my-appointments, admin, tecnico]
updated: 2026-07-18
---

# Admin de Citas (My Appointments) — Técnico

[[Booking Flow (Índice)|← Índice]] · Funcional: [[Admin — Funcional]]

## Archivos

- **Ruta:** `src/routes/my-appointments.tsx` (con TanStack Router).
- **Embebido:** `widget-embed/src/components/my-appointments.tsx` (router-free).
- Legado sin usar aquí: `widget-embed/src/lib/my-bookings.ts` (ver [[Referencia - Capa de Servicios API]] §E).

Ambas versiones comparten estructura: componente raíz + `PhoneStep`, `CompanyStep`, `OtpStep`, `AppointmentsList`, `BookingCard`, `RescheduleModal`.

## Estado (`useState`)

`step ("phone"|"company"|"otp"|"logged")`, `countryCode`, `phoneNumber`, `companies`, `selectedCompany`, `otp`, `customerSession` (token + datos), `error`. En `RescheduleModal`: `date`, `time`.

## Sesión

- Clave localStorage: **`hb-customer-session`** (JSON de `CustomerSession`).
- Al montar, un `useEffect` restaura la sesión si existe → salta a `logged`.
- `signOut()` limpia localStorage y resetea a `phone`.

## Autenticación (mutations)

| Mutation | Función API | onSuccess |
|---|---|---|
| `findCompaniesMut` | `customerFindCompanies(phone, companyId)` | 1 empresa → `otp`; varias → `company`. |
| `sendOtpMut` | `customerSendOTP(phone, companyId)` | limpia OTP, va a `otp`. |
| `verifyOtpMut` | `customerVerifyOTP(phone, otp, companyId)` | persiste sesión, va a `logged`. |

`companyId` sale de la sesión del negocio (`authenticate`), que se obtiene con `DEFAULT_CONFIG` (ruta) o `useWidgetConfig()` (embed).

## Queries

| queryKey | Función | Notas |
|---|---|---|
| `["bl-session", …]` | `authenticate` | contexto del negocio (companyId). |
| `["customer-bookings", token]` | `customerGetBookings` | **`refetchInterval: 30000`** (30s). |
| `["customer-history", token]` | `customerGetHistory(token, limit, offset)` | historial; API pagina, la UI actual no expone "load more". |
| `["bl-resched", bookingId, serviceId, barberId, date]` | `checkAvailability` | en el modal; `enabled` cuando hay `date`. |

## Acciones (mutations)

| Mutation | Función API | onSuccess |
|---|---|---|
| `cancelMut` | `customerCancelBooking(token, id)` | invalida `customer-bookings` + `customer-history`. |
| `rescheduleMut` | `customerRescheduleBooking(token, id, "{date} {time}")` | cierra modal + invalida queries. |

## Filtrado de secciones

```ts
upcoming = bookings.filter(b => !["COMPLETED","NO_SHOW","CANCELLED"].includes(b.booking_state))
past      = history.filter(b => ["COMPLETED","NO_SHOW"].includes(b.booking_state))
cancelled = … "CANCELLED"
```

## Formato de fecha/hora

`fmtDateTime` respeta `company.time_format` (12h AM/PM vs 24h) de la sesión del negocio.

## Diferencias ruta vs embebido

| Aspecto | Ruta (`src/`) | Embebido (`widget-embed/`) |
|---|---|---|
| Config negocio | `DEFAULT_CONFIG` | `useWidgetConfig()` |
| Navegación home | `<Link to="/example">` | `<a href={homeHref}>` (prop) |
| Logo | imagen estática importada | dinámico desde `widgetSession.company.company_logo` |
| "New booking" | `<Link>` | `<a href={homeHref}>` |

## Servicios que consume

Grupo B (cliente/OTP) de [[Referencia - Capa de Servicios API]]: `customerFindCompanies`, `customerSendOTP`, `customerVerifyOTP`, `customerGetBookings`, `customerGetHistory`, `customerCancelBooking`, `customerRescheduleBooking`. Más `authenticate` (contexto de negocio) y `checkAvailability` (reagendar).
