---
title: Appointment Admin
tags: [barberlytics, booking-flow, blocks, feature]
updated: 2026-07-20
type: feature
---

# Appointment Admin

[[README|← Index]] · [[Shared Core]]

## Route

`/my-appointments` (site route) — also available as the embedded widget `data-bl-widget="appointments"` ([[Embedded Widget]]).

## Functional

### Description

The **customer portal** to manage their own bookings: view upcoming appointments, review history, **cancel** and **reschedule**. It is the only surface that does **not** use the [[Shared Core|BookingFlow]]; it has its own OTP login flow and its own management UI.

It is offered in two forms:
- **Site route:** `/my-appointments`.
- **Embedded widget:** `data-bl-widget="appointments"` ([[Embedded Widget]]).

### Flows

State machine:
```
phone ──► company* ──► otp ──► logged
```
`*` company only if the phone is registered with **several** companies; if there is one, it is skipped.

1. **phone** — the customer enters their phone (country selector). Looks up which companies they are registered with.
2. **company** — if they belong to several, they pick one.
3. **otp** — enter the 6-digit code received by SMS. **"Resend code"** option.
4. **logged** — authenticated dashboard.

The session is **persisted** (localStorage), so when the customer returns they land directly in `logged` without repeating OTP until they sign out.

**Dashboard (logged)** — appointments are grouped into three sections:
- **Upcoming** — upcoming (not COMPLETED/NO_SHOW/CANCELLED). **Refreshes every 30s**.
- **Past** — completed or no-show.
- **Cancelled** — only if there are cancelled ones.

Each card shows: service (icon + name), date + start/end time, barber, location and status.

**Actions on an upcoming appointment**
- **Reschedule** — opens a modal: pick a **date** (14 days) → loads **availability** for the same barber/service → pick a **time** → confirm. Keeps the original barber and service.
- **Cancel** — cancels directly (with a spinner while processing).

> The frontend does **not** validate lead-time rules for cancelling/rescheduling; those rules are applied by the backend (returns an error if not allowed).

Past/cancelled appointments are read-only.

**Languages** — ES/EN by browser. Typical strings: "My appointments", "Upcoming", "Reschedule", "Confirm new time", "Sign out".

### Roles with access

**End customer**, identified by phone + OTP: `/my-appointments` (`src/routes/my-appointments.tsx`) runs a `phone → company → otp → logged` flow via `customerFindCompanies`, `customerSendOTP`, `customerVerifyOTP` (`src/lib/barberlytics.ts`). No staff / business role — the customer only sees their own bookings.

### Sub-features / actions

- **Resend code** — re-sends the OTP SMS.
- **Reschedule** — modal to pick a new date/time for an upcoming appointment.
- **Cancel** — cancels an upcoming appointment.
- **Sign out** — clears the session and returns to `phone`.

---

## Technical

### Components

- **Route:** `src/routes/my-appointments.tsx` (with TanStack Router).
- **Embedded:** `widget-embed/src/components/my-appointments.tsx` (router-free).
- Unused legacy here: `widget-embed/src/lib/my-bookings.ts` (see [[API Services Layer]] §E).

Both versions share structure: root component + `PhoneStep`, `CompanyStep`, `OtpStep`, `AppointmentsList`, `BookingCard`, `RescheduleModal`.

### State & contexts

`useState`: `step ("phone"|"company"|"otp"|"logged")`, `countryCode`, `phoneNumber`, `companies`, `selectedCompany`, `otp`, `customerSession` (token + data), `error`. In `RescheduleModal`: `date`, `time`.

**Session**
- localStorage key: **`hb-customer-session`** (JSON of `CustomerSession`).
- On mount, a `useEffect` restores the session if it exists → jumps to `logged`.
- `signOut()` clears localStorage and resets to `phone`.

`companyId` comes from the business session (`authenticate`), obtained with `DEFAULT_CONFIG` (route) or `useWidgetConfig()` (embed).

**Section filtering**
```ts
upcoming = bookings.filter(b => !["COMPLETED","NO_SHOW","CANCELLED"].includes(b.booking_state))
past      = history.filter(b => ["COMPLETED","NO_SHOW"].includes(b.booking_state))
cancelled = … "CANCELLED"
```

**Date/time format** — `fmtDateTime` respects `company.time_format` (12h AM/PM vs 24h) from the business session.

### Endpoints consumed

Authentication mutations:

| Mutation | API function | onSuccess |
|---|---|---|
| `findCompaniesMut` | `customerFindCompanies(phone, companyId)` | 1 company → `otp`; several → `company`. |
| `sendOtpMut` | `customerSendOTP(phone, companyId)` | clears OTP, goes to `otp`. |
| `verifyOtpMut` | `customerVerifyOTP(phone, otp, companyId)` | persists session, goes to `logged`. |

Queries:

| queryKey | Function | Notes |
|---|---|---|
| `["bl-session", …]` | `authenticate` | business context (companyId). |
| `["customer-bookings", token]` | `customerGetBookings` | **`refetchInterval: 30000`** (30s). |
| `["customer-history", token]` | `customerGetHistory(token, limit, offset)` | history; API paginates, current UI does not expose "load more". |
| `["bl-resched", bookingId, serviceId, barberId, date]` | `checkAvailability` | in the modal; `enabled` when there is a `date`. |

Action mutations:

| Mutation | API function | onSuccess |
|---|---|---|
| `cancelMut` | `customerCancelBooking(token, id)` | invalidates `customer-bookings` + `customer-history`. |
| `rescheduleMut` | `customerRescheduleBooking(token, id, "{date} {time}")` | closes modal + invalidates queries. |

Group B (customer/OTP) of [[API Services Layer]]: `customerFindCompanies`, `customerSendOTP`, `customerVerifyOTP`, `customerGetBookings`, `customerGetHistory`, `customerCancelBooking`, `customerRescheduleBooking`. Plus `authenticate` (business context) and `checkAvailability` (reschedule).

### External dependencies

- TanStack Query, TanStack Router (route version only).
- localStorage for session persistence.

### Implementation notes

**Route vs embedded differences**

| Aspect | Route (`src/`) | Embedded (`widget-embed/`) |
|---|---|---|
| Business config | `DEFAULT_CONFIG` | `useWidgetConfig()` |
| Home navigation | `<Link to="/example">` | `<a href={homeHref}>` (prop) |
| Logo | imported static image | dynamic from `widgetSession.company.company_logo` |
| "New booking" | `<Link>` | `<a href={homeHref}>` |

- History pagination exists in the API but is not surfaced in the current UI.
