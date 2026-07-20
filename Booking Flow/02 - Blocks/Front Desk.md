---
title: Front Desk
tags: [barberlytics, booking-flow, blocks, feature]
updated: 2026-07-20
type: feature
---

# Front Desk

[[README|← Index]] · [[Shared Core]]

## Route

`/` (kiosk with `DEFAULT_CONFIG`) and `/front-desk/{code}` (same kiosk, with the business encoded in the URL — base64url of the `company_script`).

## Functional

### Description

A **reception kiosk** (meant for an iPad/touch screen at the location) where staff, after authenticating, register the **check-in** of arriving customers, and —if they have no appointment— help them **book** or add them to the **waitlist** (walk-in). It reuses the embedded [[Shared Core|BookingFlow]] for the walk-in.

Two entry points:
- `/` — kiosk with `DEFAULT_CONFIG`.
- `/front-desk/{code}` — same kiosk, with the business encoded in the URL (base64url of the `company_script`).

### Flows

**Phase 1 — Staff login**
1. **staff-login** — the receptionist enters their phone (country selector) and requests an OTP. If there is a valid previous session, they can enter with "Login with Barberlytics".
2. **staff-otp** — 6-digit code (with "Resend"). On validation, the `StaffSession` is obtained and **persisted** (localStorage). The active location = the staff's first one.

**Phase 2 — Identify the customer**
3. **phone** — staff enters the **customer's** phone and taps "Check in". The system looks up the customer and their appointments for the day.

Depending on the result:
- **Blocked** customer → error "This customer is blocked".
- **1** pending appointment → **welcome** screen with the detail.
- **Several** appointments → **checkin-select** (pick which one).
- **No** appointments / customer does not exist → **no-appointment**.

**Phase 3 — Check-in**
4. **welcome / checkin-select** — shows Location · Service · Barber · Date & Time. The **"Check in"** button marks the appointment as present.
5. **checked-in** — confirmation "We will attend to you very soon" + return to start.

**Phase 4 — No appointment (walk-in)**
6. **no-appointment** — two paths:
   - **Book an appointment** → opens the embedded [[Shared Core|BookingFlow]] with the phone already loaded (skips the phone step). On booking for today, it reloads the customer's appointments.
   - **Join the waitlist** → pick **service** → **barber** → **confirm** → **waitlist-success** (shows how many people are ahead).

**Session and expiry**
- The staff session persists across reloads (localStorage) and can fall back from main-platform cookies (SSO).
- If the backend responds `closeSession` (expired token), the kiosk does an automatic **logout** and returns to `staff-login`.
- Manual **logout** clears the session and resets.

**UI extras**
- **Fullscreen** button (hidden on iPad).
- The whole kiosk is **translated** ES/EN.

### Roles with access

**Staff** authenticated by phone + OTP: the kiosk (`src/routes/index.tsx`) starts on a `staff-login` / `staff-otp` step, calling `staffSendOTP` then `staffVerifyOTP` (`src/lib/barberlytics.ts`) to obtain a `StaffSession` persisted via `saveKioskSession`. Check-in (`kioskCheckin`) and customer lookup run staff-authenticated — the end **customer is looked up, not authenticated** (no customer OTP). The surface also authenticates as the business via `authenticate({ uuid, profile: "8" })`.

### Sub-features / actions

- **Check in** — marks a customer's appointment as present.
- **Book an appointment** (walk-in) — launches the embedded BookingFlow with the phone pre-loaded.
- **Join the waitlist** — service → barber → confirm walk-in waitlist entry.
- **Resend** — re-sends the staff OTP.
- **Fullscreen** — toggles fullscreen (hidden on iPad).
- **Logout** — clears the staff session.

---

## Technical

### Components

- `src/routes/index.tsx` (~700 lines) — `FrontDesk` component (accepts `configOverride`).
- `src/routes/front-desk.$code.tsx` — wrapper that decodes `{code}` (base64url → UUID), validates format, authenticates and renders `<FrontDesk configOverride={config} />`. Uses fixed `profile:"8"`.

### State & contexts

State machine (`step`):
```
staff-login → staff-otp → phone → { welcome | checkin-select | no-appointment | booking
                                     | waitlist-service → waitlist-barber → waitlist-confirm → waitlist-success }
                                   → checked-in
```

`useState`: `staffSession`, `staffPhone`, `staffCountryCode`, `staffOtp`, `step`, `countryCode`, `phoneNumber` (customer), `customerResult`, `pendingBookings`, `selectedBooking`, `selectedService`, `waitlistBarber`, `waitlistAhead`, `error`.

**Staff session**
- `saveKioskSession` / `loadKioskSession` / `clearKioskSession` → localStorage `bl-kiosk-session` (includes `storedAt`).
- Fallback: `loadBarberlyticsCookieSession()` reads cookies `bl_token`, `bl_user`, `bl_company`, `bl_profile`, `bl_locations`, etc. (SSO with the main platform).
- Active location: `staffSession.locations[0].location_id`.
- Expiry: the kiosk APIs return `action:"closeSession"` → throws `"SESSION_EXPIRED"` → `logout()`.

### Endpoints consumed

Mutations / Queries:

| Name | API function | Effect |
|---|---|---|
| `staffSendOtpMut` | `staffSendOTP(phone)` | → `staff-otp`. |
| `staffVerifyMut` | `staffVerifyOTP(phone, otp, companyId)` | `saveKioskSession` + → `phone`. |
| `lookupMut` | `kioskCustomerBookings(staff, phone, loc)` | branches welcome / checkin-select / no-appointment / booking. Filters `booking_state === "PENDING"`. |
| `checkinMut` | `kioskCheckin(staff, bookingId, loc)` | → `checked-in`; error `SESSION_EXPIRED` → logout. |
| `servicesQ` (useQuery) | `checkAvailability` | lists services/barbers for waitlist. |
| `waitlistMut` | `addToWaitlist(widgetSession, loc, body)` | → `waitlist-success` (stores `waitlistAhead`). |
| `afterBookingLookup` | `kioskCustomerBookings` | reloads appointments after a same-day walk-in. |
| `sessionQ` (useQuery) | `authenticate(activeConfig)` | company info (`time_format`, etc.). |

Group C (staff/kiosk) of [[API Services Layer]]: `staffSendOTP`, `staffVerifyOTP`, `kioskCustomerBookings`, `kioskCheckin`, + `saveKioskSession/loadKioskSession/clearKioskSession/loadBarberlyticsCookieSession`. Group A for the walk-in: `authenticate`, `checkAvailability`, `addToWaitlist` (+ everything in the [[Shared Core]]).

### External dependencies

- TanStack Router / TanStack Query.
- localStorage + cookies (SSO with the main platform).
- Fullscreen API (browser).

### Implementation notes

**Walk-in: props to the core**
```tsx
<BookingFlow
  onClose={resetCustomer}          // back to "phone"
  initialPhone={phone}             // skips the phone step
  onBooked={handleBooked}          // reloads appointments if booked today
  configOverride={activeConfig}
  utmParams={{ utm_source:"front_desk", utm_medium:"kiosk", utm_campaign:null }}
/>
```

**`index.tsx` vs `front-desk.$code.tsx`**

| | `index.tsx` (`/`) | `front-desk.$code.tsx` (`/front-desk/{code}`) |
|---|---|---|
| Config | `DEFAULT_CONFIG` (or `configOverride`) | decodes UUID from the `code`, `profile:"8"` |
| Role | reusable `FrontDesk` component | wrapper: validates code, authenticates, mounts `FrontDesk` |
| Error screens | — | "Invalid link" / "Unavailable" / spinner |

**i18n** — everything with `useT()`. Time format respects `staffSession.formatHour` or `company.time_format`.
