---
title: Calendar
tags: [barberlytics, frontend, calendar-appointments, feature]
updated: 2026-07-20
type: feature
---
# Calendar

## Route

`/calendar` — main schedule-management screen.

## Functional

### Description
Main calendar view. Shows the appointments and block-times of the selected barbershop/barber across 3 views: `day` (columns per barber or individual), `agenda` (scrollable list), `month` (monthly grid with per-day occupancy level). Allows creating appointments, walk-ins, quick sales, checkouts, block-times, and viewing the waitlist from the header.

### Flows
1. On mount, `CalendarScreen` decides what to render based on `app.profile`: barbers (5, 6) → `barber` view (only their calendar); everyone else → `business` view (team).
2. `HeaderCalendar` mounts the member selector (`MemberSelect`), prev/next day buttons, `InputCalendar` (date picker), the filters dropdown, and the actions dropdown (create appointment, quick sale, walkin, checkout).
3. `calendar.view` (context) controls whether `CalendarBarber`, `CalendarTeam`, `Agenda`, or `Month` is rendered.
4. In `day` view with `calendar.userId` set → `CalendarBarber` (hourly grid for one barber).
5. In `day` view with `calendar.userId === null` (team) → `CalendarTeam` (columns for all barbers).
6. Real-time via the `useCalendarGetUpdateByBarber` / `useCalendarGetUpdateByAllBarbers` hooks to refresh after remote changes.
7. Clicking an appointment → opens `CalendarViewAppointment` in `RightModal2` with tabs (info, notes, history, payment).
8. Drag & drop of appointments → `PUT /booking/:id`.

**Alternative flows / edge cases**
- Profile change (via `DropdownProfile`): if it switches to barber, `barberSelected` is set with data from localStorage; if it switches to business, it resets and the team view is shown.
- `calendar.working === true`: shows only the barbers working in the current shift.
- `endHour === '24:00'` or `'00:00'` is normalized to `'23:59:59'` for computing the `end` hour.
- Automatic refresh every 60s (`updateTime`) — if the calendar day changed and the user is on a past date, it auto-updates to today.

### Roles with access
- **Owner** (1) — yes, team + barber view.
- **Admin** (2) — yes.
- **Manager** (3) — yes.
- **Receptionist** (4) — yes.
- **Barber** (5) — yes, only their own calendar.
- **Barber self-employed** (6) — yes, only their own calendar.

Header-specific actions limited by permissions:
- `booking.create` → create appointment, walkin, waitlist.
- `bills.create` → quick sale.
- `pos.view` → checkout button.
- `team/barbers.view` → working hours menu.
- `calendar/blocktime.create` → create blocks from the barber menu.

### Sub-features / actions
- View switching (day / agenda / month).
- Date change (prev/next buttons or date picker).
- Barber / all team / working selection.
- Create appointment (right modal `ModalCreateAppointment`).
- Create walk-in (`BodyAddWalkingModal`).
- Create quick sale (`BodyCheckoutQuickSaleModal`).
- View waitlist (`BodyWaitlistModal`) + add to waitlist (`ModalCreateWaitList`).
- View pending checkout (`BodyCheckoutListStatusModal`).
- Create/view block-time per barber.
- View day info in month view (`BodyModalDayInformation`).

---

## Technical

### Components
- `src/components/Migrar/screens/Calendar/CalendarScreen.jsx` — orchestrator. Decides `render` (`barber` | `business`) and mounts `HeaderCalendar` + one of the views.
- `src/components/Migrar/screens/Calendar/Headers/HeaderCalendar.jsx` — top bar with the member selector, date, view, and actions menu (+ 6 side modals).
- `src/components/Migrar/screens/Calendar/CalendarBarber.jsx` — hourly grid for one barber (1075 lines). Uses configurable slot heights, the red "now" line, drag & drop, block-times.
- `src/components/Migrar/screens/Calendar/CalendarTeam.jsx` — grid with columns per barber (1214 lines). Distributes events, adjusts width per barber.
- `src/components/Migrar/screens/Calendar/Agenda.jsx` — paginated list of the day's appointments.
- `src/components/Migrar/screens/Calendar/Month.jsx` — monthly grid with a per-day occupancy heatmap.
- `src/components/Migrar/screens/Calendar/CalendarViewAppointmentScreens/CalendarViewAppointment.jsx` — appointment detail modal (tabs: info, notes, history, payment).
- `src/components/Migrar/screens/Calendar/CalendarViewDayInformation/BodyModalDayInformation.jsx` — day info in month view (tabs: appoinments, blocks, clients).
- `src/components/Migrar/screens/Calendar/CreateAppointment/ModalCreateAppointment.jsx` — appointment creation flow (multi-step).
- `src/components/Migrar/screens/Calendar/CreateAppointment/ModalConfirmAppointment.jsx` — final confirmation.
- `src/components/Migrar/screens/Calendar/CreateAppointment/ModalCreateWaitList.jsx` — creation of a waitlist entry.
- `src/components/Migrar/screens/Calendar/CreateAppointment/ModalEditBarbers.jsx`, `ModalEditClients.jsx`, `ModalEditDateAndTime.jsx`, `ModalEditServices.jsx`, `ModalSelectClients.jsx` — sub-modals of the flow.
- `src/components/Migrar/screens/Calendar/Modals/StatusAppointment.jsx`, `CancelAppointment.jsx`, `ValidationCodeCancelAppointment.jsx`, `ResultCancelAppointment.jsx` — status change and cancellation.
- `src/components/Migrar/screens/Calendar/components/Cards/Appointments/CardAppointment10/15/30/60.jsx` — appointment cards by duration.
- `src/components/Migrar/screens/Calendar/components/Blocks/CardBlocktime10/15/30/60.jsx` — block-time cards.
- `src/components/Migrar/screens/Calendar/components/MemberSelect/MemberSelect.jsx` — barbers dropdown.

### State & contexts
- `AppContext` — `profile`, `permissions`, `timezone`, `startHour`, `endHour`, `timeSlot`, `formatHour`, `locationId`, `company`.
- `CalendarContext` — `date`, `view` (day/agenda/month), `userId`, `barberSelected`, `working`, `team`, `reload`.
- Abundant local state: visible modals, canvas dimensions (`availableWidth`), clock line position (`timelinePosition`), etc.
- Custom hooks:
  - `useCalendarGetUpdateByBarber(company, locationId, date, userId)`.
  - `useCalendarGetUpdateByAllBarbers(company, locationId, date)`.
  - `useFetch`.

### Endpoints consumed
| Verb | Route | When | Notes |
|-------|------|--------|-------|
| GET | `/calendar` | On change of `date`, `userId`, `locationId` | Query: `date`, `timezone`. Main barber/team fetch. |
| GET | `/calendar/:bookingId` | Click on appointment | Detail used in `CalendarViewAppointment`. |
| PUT | `/booking/:id` | Drag & drop | Updates start/end/barber. |
| GET | `/calendar/month`, `/calendar/month/team`, `/calendar/month/:userId` | Month view | Occupancy per day. |
| GET | `/agenda` | Agenda view | Paginated. |

### External dependencies
- `moment-timezone` — hour and timezone handling.
- `react-i18next`.
- MUI cards (`Divider`).
- Real-time backend (probably via sockets or polling in `useCalendarUpdate`).

### Implementation notes
- `CalendarBarber` and `CalendarTeam` are very large components (>1000 lines each) that share a lot of grid logic — clear candidates for refactoring.
- The `/calendar` endpoint is not prefixed with `/dashboard` or `/api` — the route is literal.
- `queryParamsBarber` in `Month.jsx` only sends `date` and `timezone` — it does not send `locationId`; check whether the backend infers it from the `Location` header.
- `console.log("AQUI ENTRO", calendar)` in `Month.jsx:44` — debug left in production.
- Cross-links: [[Search Appointment]], [[Checkout Appointment]], [[Customer Appointment Detail]], [[Booking (public)]].
