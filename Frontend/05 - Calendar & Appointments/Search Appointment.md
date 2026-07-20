---
title: Search Appointment
tags: [barberlytics, frontend, calendar-appointments, feature]
updated: 2026-07-20
type: feature
---
# Search Appointment

## Route

`/search-appointment` — quick appointment search.

## Functional

### Description
A screen dedicated to searching within all current appointments (not closed/billed) of the business. The search filters on the frontend by customer name, service, barber, phone, or email.

### Flows
1. User opens `/search-appointment`.
2. `GET /booking/current-appointments` runs — returns all active appointments.
3. The user types in the input; `filteredAppointments` (`useMemo`) filters the list locally by partial (case-insensitive) match on `customer_fullname`, `service_name`, `barber_fullname`, `customer_phone`, `customer_email`.
4. If there are results, they are listed as `CardAppointment30`.
5. Click on a card → opens `RightModal2` with `StatusAppointment` to view/change the appointment status.
6. No results → `EmptyState` with the `noMatches` image.

**Alternative flows / edge cases**
- With an empty `searchTerm`, nothing is shown (by design, to avoid listing everything).
- "Back" button (`fa-arrow-left`) → `nav(-1)`.
- Clearing the input (the `cancel` icon) clears the term.
- The block-time modals are imported and ready to render, but there is no visible handler in the JSX to open them from this screen — dead code or prepared for a future feature.

### Roles with access
- All authenticated profiles (there are no permission checks in the component). The backend endpoint filters by company/location.

### Sub-features / actions
- Partial multi-field search.
- Open `StatusAppointment` to change status, add notes, mark as completed/no-show/cancel.
- Create another appointment (via `ModalCreateAppointment` with `initialData` — `create` or `createAnother` mode).

---

## Technical

### Components
- `src/components/Migrar/screens/Calendar/SearchAppointment.jsx` (248 lines).
- `src/components/Migrar/screens/Calendar/components/Cards/Appointments/CardAppointment30.jsx` — row card.
- `src/components/Migrar/screens/Calendar/Modals/StatusAppointment.jsx` — status modal.
- `src/components/Migrar/screens/Calendar/CreateAppointment/ModalCreateAppointment.jsx` — creation (imported, no evident visible driver here).
- `src/components/atoms/Cards/Calendar/BodyViewBlockTimeModal.jsx`, `BodyCreateBlockTimeModal.jsx` — imported with no active handler.
- `src/components/Migrar/componentes/emptyState/EmptyState.jsx` — empty state.

### State & contexts
- Local state: `data`, `searchTerm`, `appointment`, `showResult`, `modalStatus`, `openModalCreateAppointment`, `modalBlockTimeCreate`, `modalBlockTimeView`, `selectedBlockId`, `barberId`, `appointmentMode`, `closeInternCreateAppointment`, `cancelAction`.
- Hooks: `useFetch`, `useTranslation`, `useNavigate`.
- Does not consume `AppContext` or `CalendarContext` directly.

### Endpoints consumed
| Verb | Route | When | Notes |
|-------|------|--------|-------|
| GET | `/booking/current-appointments` | On mount | Returns all current appointments. |

### External dependencies
- `@mui/material` (Divider).
- `react-i18next`, `react-router-dom`.

### Implementation notes
- Technical debt: the `BodyViewBlockTimeModal` and `BodyCreateBlockTimeModal` modals are imported and rendered in the JSX (lines 186-222), but there are no events that trigger them from this screen. Dead code or a feature in preparation.
- `handleKeyDown` is an empty stub (only detects `Enter` with no action).
- 100% client-side filter — be careful with large lists (>500 items could degrade performance).
- Cross-links: [[Calendar]], [[Checkout Appointment]].
