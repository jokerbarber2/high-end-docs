---
title: Referencia — Capa de Servicios API
tags: [barberlytics, booking-flow, api, referencia]
updated: 2026-07-18
---

# Referencia — Capa de Servicios API

[[Booking Flow (Índice)|← Índice]]

Todas las llamadas de red viven en `src/lib/barberlytics.ts` (copiado en `widget-embed/src/lib/barberlytics.ts`). Base URL: `import.meta.env.VITE_API_URL ?? "https://appd.barberlytics.com"`.

## Headers de autenticación del negocio

`authHeaders(session, location?)` produce:
```
Content-Type: application/json
Authorization: <JWT del negocio>
Profile:  <profile>
Company:  <company_id>
Location: <location_id | "null">
Timezone: <timezone>
```

## A. Booking (negocio) — usan `authHeaders`

| Función | Método + Endpoint | Devuelve / Notas |
|---|---|---|
| `authenticate(cfg)` | POST `/check-booking-script` | `Session` (token) + luego GET `/companies-booking/{id}` para `default_location` y `CompanyInfo` (nombre, logo, horario, `time_format`). |
| `getCompany(s)` | GET `/companies-booking/{id}` | Datos crudos de la compañía. |
| `getLocations(s)` | GET `/companies/locations` | `Location[]`. |
| `findCustomerByPhone(s, phone, loc)` | GET `/get_customers_by_company/{phone}` | `Customer \| null`. Normaliza a `+<dígitos>`. |
| `createCustomer(s, loc, data)` | POST `/customers` | `Customer`. `customer_origin_create: "BOOKING"`. |
| `checkAvailability(s, loc, body)` | POST `/calendar/check-availability` | `{ barbers, services, scheduled_dates }`. `type_appointment:"ONLINE"`; body opcional `date`. |
| `createBooking(s, loc, body)` | POST `/pos` | Crea booking (dentro de `bookings[]`). Un servicio por llamada. `booking_type/origin:"ONLINE"`, `booking_repeat:"DOESNT_REPEAT"`, UTMs opcionales. |
| `getBarberDetail(s, barberId, loc)` | GET `/team/barbers/{id}` | `BarberDetail` (galería, servicios, testimonios). |
| `getLastAppointments(s, phone, loc)` | GET `/customers/last/appointments/{phone}` | `LastBooking[]` (para *Welcome back* + rebook). Incluye `customer_fov_cycle`. |
| `getOnlinePaymentMethods(s, loc)` | GET `/settings/online-payment-methods` | `PaymentMethod[]`. |
| `addToWaitlist(s, loc, body)` | POST `/waitlist` | `{ success, waitlist_id? }`. `waitlist_date: [{date, rango}]`. |

## B. Cliente (portal My Appointments) — token de cliente OTP

Headers: sólo `Content-Type` + `Authorization: <customer token>`.

| Función | Método + Endpoint | Uso |
|---|---|---|
| `customerFindCompanies(phone, companyId)` | POST `/customer/find-companies` | Compañías del teléfono (multi-empresa). |
| `customerSendOTP(phone, companyId)` | POST `/customer/login` | Envía OTP por SMS. |
| `customerVerifyOTP(phone, otp, companyId)` | POST `/customer/verify-login` | Devuelve `CustomerSession` (token + customer + company). |
| `customerGetBookings(token)` | GET `/customer/my-bookings` | Próximas citas. |
| `customerGetHistory(token, limit, offset)` | GET `/customer/my-bookings/history` | Historial paginado. |
| `customerCancelBooking(token, id)` | PUT `/customer/my-bookings/{id}/cancel` | Cancelar. |
| `customerRescheduleBooking(token, id, datetime)` | PUT `/customer/my-bookings/{id}/reschedule` | Reagendar (`booking_datetime`). |
| `customerCheckinBooking(token, id)` | PUT `/customer/my-bookings/{id}/checkin` | Check-in con token de cliente (alternativo al kiosco). |

## C. Staff / Kiosco — token de staff OTP

| Función | Método + Endpoint | Uso |
|---|---|---|
| `staffSendOTP(phone)` | POST `/login` (`{fuser}`) | OTP al staff. Ignora `code "0057"`. |
| `staffVerifyOTP(phone, otp, companyId)` | POST `/verifylogin` (`{fuser,fotp,company_id}`) | `StaffSession` (token, locations, profile, formatHour…). Valida pertenencia a la compañía. |
| `kioskCustomerBookings(staff, phone, loc)` | POST `/kiosk/customer-bookings` | `{ customer, bookings }`. Headers con token de staff. `action:"closeSession"` → sesión expirada. |
| `kioskCheckin(staff, bookingId, loc)` | PUT `/kiosk/checkin/{id}` | Check-in en sala. |

### Sesión del kiosco (localStorage / cookies)
- `saveKioskSession` / `loadKioskSession` / `clearKioskSession` → clave `bl-kiosk-session`.
- `loadBarberlyticsCookieSession` → fallback leyendo cookies `bl_token`, `bl_user`, `bl_company`, `bl_profile`, etc. (SSO con la plataforma principal).

## D. Utilidades

- `normalizePhone(input)` → `"+<dígitos>"` (E.164-ish).
- `readUtmFromUrl()` → lee `utm_source/medium/campaign` de la URL.
- `encodeBookingCode(uuid)` → base64url para `/book/{code}` y `/front-desk/{code}`.
- `DEFAULT_CONFIG` → uuid demo + `profile "8"` + `America/Bogota`.

## E. Nota sobre `my-bookings.ts` (legado)

`widget-embed/src/lib/my-bookings.ts` es un almacén **local (localStorage)** con datos mock/seed. `BookingFlow` llama `addBooking(...)` tras reservar para guardar una copia local, pero **[[Admin — Técnico|My Appointments]] NO lo lee** (usa los endpoints `/customer/*`). Es efectivamente legado.
