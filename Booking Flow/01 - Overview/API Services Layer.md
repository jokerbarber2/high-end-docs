---
title: API Services Layer
tags: [barberlytics, booking-flow, overview, reference]
updated: 2026-07-20
type: reference
---

# API Services Layer

[[README|← Index]]

All network calls live in `src/lib/barberlytics.ts` (copied into `widget-embed/src/lib/barberlytics.ts`). Base URL: `import.meta.env.VITE_API_URL ?? "https://appd.barberlytics.com"`.

## Business authentication headers

`authHeaders(session, location?)` produces:
```
Content-Type: application/json
Authorization: <business JWT>
Profile:  <profile>
Company:  <company_id>
Location: <location_id | "null">
Timezone: <timezone>
```

## A. Booking (business) — use `authHeaders`

| Function | Method + Endpoint | Returns / Notes |
|---|---|---|
| `authenticate(cfg)` | POST `/check-booking-script` | `Session` (token) + then GET `/companies-booking/{id}` for `default_location` and `CompanyInfo` (name, logo, schedule, `time_format`). |
| `getCompany(s)` | GET `/companies-booking/{id}` | Raw company data. |
| `getLocations(s)` | GET `/companies/locations` | `Location[]`. |
| `findCustomerByPhone(s, phone, loc)` | GET `/get_customers_by_company/{phone}` | `Customer \| null`. Normalizes to `+<digits>`. |
| `createCustomer(s, loc, data)` | POST `/customers` | `Customer`. `customer_origin_create: "BOOKING"`. |
| `checkAvailability(s, loc, body)` | POST `/calendar/check-availability` | `{ barbers, services, scheduled_dates }`. `type_appointment:"ONLINE"`; optional `date` in body. |
| `createBooking(s, loc, body)` | POST `/pos` | Creates booking (inside `bookings[]`). One service per call. `booking_type/origin:"ONLINE"`, `booking_repeat:"DOESNT_REPEAT"`, optional UTMs. |
| `getBarberDetail(s, barberId, loc)` | GET `/team/barbers/{id}` | `BarberDetail` (gallery, services, testimonials). |
| `getLastAppointments(s, phone, loc)` | GET `/customers/last/appointments/{phone}` | `LastBooking[]` (for *Welcome back* + rebook). Includes `customer_fov_cycle`. |
| `getOnlinePaymentMethods(s, loc)` | GET `/settings/online-payment-methods` | `PaymentMethod[]`. |
| `addToWaitlist(s, loc, body)` | POST `/waitlist` | `{ success, waitlist_id? }`. `waitlist_date: [{date, rango}]`. |

## B. Customer (My Appointments portal) — customer OTP token

Headers: only `Content-Type` + `Authorization: <customer token>`.

| Function | Method + Endpoint | Use |
|---|---|---|
| `customerFindCompanies(phone, companyId)` | POST `/customer/find-companies` | Companies for the phone (multi-company). |
| `customerSendOTP(phone, companyId)` | POST `/customer/login` | Sends OTP via SMS. |
| `customerVerifyOTP(phone, otp, companyId)` | POST `/customer/verify-login` | Returns `CustomerSession` (token + customer + company). |
| `customerGetBookings(token)` | GET `/customer/my-bookings` | Upcoming appointments. |
| `customerGetHistory(token, limit, offset)` | GET `/customer/my-bookings/history` | Paginated history. |
| `customerCancelBooking(token, id)` | PUT `/customer/my-bookings/{id}/cancel` | Cancel. |
| `customerRescheduleBooking(token, id, datetime)` | PUT `/customer/my-bookings/{id}/reschedule` | Reschedule (`booking_datetime`). |
| `customerCheckinBooking(token, id)` | PUT `/customer/my-bookings/{id}/checkin` | Check-in with customer token (alternative to the kiosk). |

## C. Staff / Kiosk — staff OTP token

| Function | Method + Endpoint | Use |
|---|---|---|
| `staffSendOTP(phone)` | POST `/login` (`{fuser}`) | OTP to staff. Ignores `code "0057"`. |
| `staffVerifyOTP(phone, otp, companyId)` | POST `/verifylogin` (`{fuser,fotp,company_id}`) | `StaffSession` (token, locations, profile, formatHour…). Validates membership in the company. |
| `kioskCustomerBookings(staff, phone, loc)` | POST `/kiosk/customer-bookings` | `{ customer, bookings }`. Headers with staff token. `action:"closeSession"` → expired session. |
| `kioskCheckin(staff, bookingId, loc)` | PUT `/kiosk/checkin/{id}` | Check-in in the room. |

### Kiosk session (localStorage / cookies)
- `saveKioskSession` / `loadKioskSession` / `clearKioskSession` → key `bl-kiosk-session`.
- `loadBarberlyticsCookieSession` → fallback reading cookies `bl_token`, `bl_user`, `bl_company`, `bl_profile`, etc. (SSO with the main platform).

## D. Utilities

- `normalizePhone(input)` → `"+<digits>"` (E.164-ish).
- `readUtmFromUrl()` → reads `utm_source/medium/campaign` from the URL.
- `encodeBookingCode(uuid)` → base64url for `/book/{code}` and `/front-desk/{code}`.
- `DEFAULT_CONFIG` → demo uuid + `profile "8"` + `America/Bogota`.

## E. Note on `my-bookings.ts` (legacy)

`widget-embed/src/lib/my-bookings.ts` is a **local (localStorage)** store with mock/seed data. `BookingFlow` calls `addBooking(...)` after booking to save a local copy, but **[[Appointment Admin|My Appointments]] does NOT read it** (it uses the `/customer/*` endpoints). It is effectively legacy.
