---
title: Booking (public)
tags: [barberlytics, frontend, calendar-appointments, feature]
updated: 2026-07-20
type: feature
---
# Booking (public)

## Route

`/booking` — public booking stub screen.

## Functional

### Description
Placeholder / test screen for the public booking flow (end customer booking online without being logged into the barbershop). It currently has NO real flow: it only shows an "Open modal" button that opens an empty modal with the word "Children". The real public booking module is under development.

### Flows
1. User opens `/booking`.
2. Sees an "Open modal" button.
3. Click → opens `ModalBooking` with dummy content.

**Alternative flows / edge cases**
- None functional. It is a test screen.

### Roles with access
- The route is inside the authenticated layout (`<App />` in `Router.jsx`), which is inconsistent with the idea of "public booking". Any logged-in user can see it, but there is no real action.

### Sub-features / actions
- Open a placeholder modal.

---

## Technical

### Components in `src/components/Migrar/BookingFlow/`
- `screens/TestScreen.jsx` — the current stub screen (25 lines). It is the component mounted at `/booking`.
- `components/Modal/ModalBooking.jsx` — reusable right modal ("booking" variant of the general `RightModal2`, with its own CSS classes `rightmodal-*-booking`).
- `components/Modal/ModalBooking.css`.
- `components/AppointmentSummaryCard/AppointmentSummaryCard.jsx` + `.css` — appointment summary card; NB: another version exists at `src/components/atoms/Cards/Categories/AppointmentSummaryCard.jsx`, which is the one used across the rest of the app (checkout, calendar view, POS modals). The `BookingFlow/` version looks like an independent fork with no consumers.

### State & contexts
- Only local `useState` for the modal's visibility.

### Endpoints consumed
- None.

### External dependencies
- None special.

### Implementation notes
- **Feature under construction**: the `BookingFlow/` module is practically empty. There is only 1 screen (`TestScreen`) and 2 reusable components (one of which duplicates functionality already existing in `atoms/`).
- **Technical debt**: consolidate the `AppointmentSummaryCard` duplication — decide whether `BookingFlow/components/AppointmentSummaryCard` is an intentional fork or whether it should be deleted in favor of the `atoms/` version.
- **TestScreen** in production (imported in Router.jsx:159 and mounted at `/booking`) — consider removing it from the route until the real flow is ready, or at least putting it behind a feature flag.
- Cross-links: [[Calendar]] (internal calendar, not public).
