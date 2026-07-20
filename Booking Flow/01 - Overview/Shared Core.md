---
title: Shared Core — BookingFlow
tags: [barberlytics, booking-flow, overview, overview]
updated: 2026-07-20
type: overview
---

# Shared Core — `BookingFlow`

[[README|← Index]] · [[Architecture]]

`BookingFlow` (`src/components/booking-flow.tsx`, ~1970 lines) is the **booking engine** consumed by the 4 surfaces: [[Embedded Widget|widget]], [[Direct Link|direct link]], [[Front Desk|kiosk]] and the demo site. Each surface only changes the **container** and the **props**.

## 1. Signature and props

```ts
BookingFlow({ onClose, initialPhone, onBooked, configOverride, utmParams })
```
| Prop | Type | Use |
|---|---|---|
| `onClose` | `() => void` | X button. Without it, the X is not shown. |
| `initialPhone` | `string` | Pre-fills phone and **auto-skips** the phone step (kiosk). |
| `onBooked` | `(bookedDates: string[]) => void` | Callback after confirming (kiosk reloads appointments). |
| `configOverride` | `Config` | Forces `uuid`/`profile` (direct link, kiosk). |
| `utmParams` | `UtmParams` | Origin of the booking. |

## 2. State machine (`step`)

```ts
type Step = "phone" | "profile" | "welcome" | "location" | "service"
          | "barber-detail" | "datetime" | "confirm" | "payment" | "done";
```

```
phone ──► (new) ──► profile ──┐
   │                           ▼
   └──► (with history) ──► welcome ──► confirm ──► payment* ──► done
                              │
   (new / "choose different")──► location* ──► service ⇄ barber-detail ──► datetime ──► confirm
```
`*` conditional: `location` only if >1 location; `payment` only if there are online payment methods.

### Steps
1. **phone** — phone + country selector; business card (logo, "Open today", phone). Auto-skips with `initialPhone`.
2. **profile** — new customer registration ("Let's get to know you": First/Last name, Email; read-only phone). `createCustomer`.
3. **welcome** ("Welcome back") — customer with history; preselects last visit + inline date/time picker (§5).
4. **location** — location selection (only if several). Auto-skips if one.
5. **service** — *Services* / *Barbers* tabs; services by category; multi-service if `MULTI_SERVICE_ENABLED`; loading/empty states.
6. **barber-detail** — barber profile (gallery, services, testimonials) + "Select this barber".
7. **datetime** — 14-day calendar + slots by time band (`TimeGroups`); if no slots → `NextAvailability` (next date + waitlist).
8. **confirm** — summary of accumulated bookings (`confirmedBookings`); edit/add/continue.
9. **payment** — if the business has online methods (`getOnlinePaymentMethods`).
10. **done** — confirmation + client-generated **ICS** download.

## 3. Queries

| queryKey | Function | When |
|---|---|---|
| `["bl-session", uuid]` | `authenticate` | On mount (JWT + company). |
| `["bl-locations", token]` | `getLocations` | After session. |
| `["bl-avail-base", customer, location, nextWeekday]` | `checkAvailability` (no service/barber) | Base: barbers + services of the location. |
| `["bl-avail-slots", customer, location, barber, service, date]` | `checkAvailability` (with date) | Slots for the day (datetime **and** welcome). |
| `["bl-barber-detail-services", barber, location]` | `getBarberDetail` | Reconcile barber. |
| `["bl-payment-methods", location]` | `getOnlinePaymentMethods` | Payment step. |
| `["bl-welcome-next", …]` | `checkAvailability` (loop) | Welcome: next date with slots. |
| `["bl-next-avail", …]` | `checkAvailability` (loop) | `NextAvailability`. |
| `["bl-other-barber", …]` | `checkAvailability` | Alternative barbers. |

## 4. Mutations

- **`findOrCreate`** (phone): `findCustomerByPhone`; exists → `getLastAppointments` (welcome); no → `profile`. Detects **blocked** customer.
- **`submitProfile`**: `createCustomer`.
- **`book`** (confirm): **one `createBooking` per service** (backend accepts 1). `onSuccess`:
  - `addBooking(...)` → local copy in `my-bookings` (localStorage, legacy).
  - `invalidateQueries(["bl-avail-base"])`.
  - `onBooked?.(dates)`.
  - `setStep("done")`.

## 5. Welcome back — highlighted logic

- **Preselection:** `useEffect` (guarded with `step==="welcome"`) sets service/barber/location from `lastBooking`.
- **Suggested day (FOV):** `welcomeSuggested` = last visit + `customer_fov_cycle`, capped at today. It is the preselected day.
- **5-day window:** `welcomeDays` = 2 before + 2 after the suggested day (no past days) + **"More"** chip → jumps to `datetime` (full calendar) preserving the selection.
- **Availability scan:** if the suggested day has **no slots**, `welcomeNextAvailQ` walks up to 14 days and **preselects** the next date with slots, recentering the window (`welcomeAnchor`). Shows "Checking next dates…".
- **"Choose something different":** `startNewFromWelcome` clears the preselection (service, barber, date, time, tab) and starts the full flow; keeps the location so it does not invalidate the availability cache.

## 6. Sub-components / helpers

- **`TimeGroups`** — datetime slots by band (morning/afternoon/evening).
- **`SlotScroller`** — **paginated** carousel of hours (welcome): uniform width (82px), only full columns (`overflow:hidden`, `justifyContent:center`), ‹ › arrows always present (disabled at edges, aligned to the slot). **No time cut off.**
- **`NextAvailability`** — empty state of datetime: next date + **waitlist** (`addToWaitlist`, ranges MORNING/AFTERNOON/EVENING/ANYTIME).
- **`TrustFooter`** — badges (Secure booking · Takes less than 1 minute · Trusted by our clients) on one line.
- **Anti-double-booking:** in datetime, times already taken by the same barber in the same session are hidden (`confirmedBookings`).

## 7. Chrome (header)

- **welcome:** no bar; only a **floating X** top-right.
- **rest:** a single **bar**: `← back` · breadcrumb (Location › Service/Barber › Date & Time › Confirm) or title · `X`.
- **phone/profile/done:** X integrated next to the title.

## 8. i18n

Every visible string goes through `useT()` (key = English). ES translations in `lib/i18n.tsx`.
