---
title: Notifications Center
tags: [barberlytics, frontend, marketing, feature]
updated: 2026-07-20
type: feature
---
# Notifications Center

## Route

`/notifications-center`

## Functional

### Description
Center for configuring the platform's notifications (push and email). It is organized into sub-tabs by user/recipient profile and allows each event to be enabled or disabled individually. It applies to the Owner and to location administration; the other profiles do not reach this screen from the settings menu.

### Flows
1. Owner or Admin goes to `/settings` and clicks "Notifications center".
2. The screen opens with six horizontal tabs (`TabsNavigationsList`), one for each recipient role.
3. Each tab loads the corresponding switches (push and/or email) from `notifications/center/<uuid>`.
4. The user changes the switches → on save (the internal form's button) a `POST` is made to `notifications/center` with the flags object.
5. The screen has no global save footer: each sub-tab persists its own form.

**Alternative flows / edge cases**
- If no prior record exists, the backend returns default values (`1` for push, almost all active; `0` for several email reports).
- The section IDs (`12327fec-…`) are hardwired in each sub-screen; they are not resolved dynamically in the frontend.

### Sub-tabs
1. `NotificationsAdminScreen` — Location admin (`t("notificationCenter.localAdmin")`).
2. `NotificationsComissionScreen` — Commission barber.
3. `NotificationsRentScreen` — Rent barber.
4. `NotificationsFrontDeskScreen` — Receptionist / Front desk.
5. `NotificationsOwnerScreen` — Owner (daily, weekly, monthly reports, KPIs, imports, retention, occupancy, etc.).
6. `NotificationsCustomerScreen` — Notifications that customers receive (appointment reminder, promotions, surveys).

### Roles with access
- **Owner** (profile 1) — yes. Link visible in `SettingsScreen`.
- **Admin** (profile 2) — yes.
- **Manager** (profile 3) — yes (only if `app.profile === 3` per `SettingsScreen`).
- **Receptionist** (profile 4) — no (the block does not appear in their settings view).
- **Barber / Barber self-employed** (profile 5, 6) — no.

### Sub-features / actions
- Toggle push/email per event (uses `InputSwitch`).
- Some numeric fields such as `notification_occupation_percentage`, `notification_barber_retention_percentage` to define thresholds.
- Changing tab preserves each form's internal state (React keeps it as long as the tree is not unmounted).

---

## Technical

### Components
- `src/components/Migrar/screens/Settings/Notifications/NotificationsCenterTabs.jsx` — main container with `HeaderViewScreen` + `TabsNavigationsList`.
- `src/components/Migrar/screens/Settings/Notifications/NotificationsAdminScreen.jsx`
- `src/components/Migrar/screens/Settings/Notifications/NotificationsComissionScreen.jsx`
- `src/components/Migrar/screens/Settings/Notifications/NotificationsRentScreen.jsx`
- `src/components/Migrar/screens/Settings/Notifications/NotificationsFrontDeskScreen.jsx`
- `src/components/Migrar/screens/Settings/Notifications/NotificationsOwnerScreen.jsx`
- `src/components/Migrar/screens/Settings/Notifications/NotificationsCustomerScreen.jsx`
- `src/components/atoms/Tabs/TabsNavigationsList.jsx` — tab navigator.

### State & contexts
- `useForm` (react-hook-form) per sub-screen.
- Does not consume `AppContext` directly in the `Tabs`, but each sub-screen uses `HandlerApp` and `useFetch`, which do read from the context (token, company, locationId).

### Endpoints consumed
| Verb | Path | When | Notes |
|-------|------|--------|-------|
| GET   | `notifications/center/<section_uuid>` | On mount of each sub-screen | The UUID (`12327fec-…`) is hardcoded per recipient type. |
| POST  | `notifications/center` | On saving each sub-screen's form | Sends the `notification_*_push` / `notification_*_email` flags. |

### External dependencies
- `react-i18next` for labels.
- `firebase/messaging` to receive push at runtime (not on this screen, but in `MainHeader` → see [[In-app Notifications]]).

### Implementation notes
- Incomplete UI section: there are many flags defined in the default state that have no visible switch; the backend still receives them with the default value.
- The hardcoded UUIDs are technical debt; if the backend changes these IDs, the screen stops working.
- Cross-links: [[In-app Notifications]], [[Firebase]], [[Settings Root]].
