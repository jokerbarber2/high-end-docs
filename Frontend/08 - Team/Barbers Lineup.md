---
title: Barbers Lineup
tags: [barberlytics, frontend, team, feature]
updated: 2026-07-20
type: feature
---
# Barbers Lineup

## Route

`/team/barbers/lineup`

## Functional

### Description
Configuration of the order in which barbers are assigned for in-person service (walk-in) and for online bookings. It has two sub-tabs (Walk-in / Online), each with its own ordering form.

### Sub-tabs
1. **Walk-in** (`WalkinFormScreen`) — order for customers who arrive without an appointment.
2. **Online** (`OnlineFormScreen`) — order for online bookings.

### Flows
1. Requires `app.locationId`; if missing it redirects to `/team/barbers`.
2. Each tab loads and edits its own array (`walkInForm`, `onlineForm`).
3. On Save → `POST team/barbers/lineup/walkin-online` with:
   ```
   {
     online_form: onlineForm,
     walkin_form: walkInForm
   }
   ```
4. On success → toast + navigates to `/team/barbers` (screen 0).

**Alternative flows / edge cases**
- Cancel triggers a modal from `HeaderEditScreen`.
- The component shares its visual structure with [[Booking Lineup]].

### Roles with access
- Requires `app.permissions["team/barbers/lineup/walkin-online"]` with `view`/`update`.

### Sub-features / actions
- Reorder barbers via drag/drop (implemented in the sub-forms).
- Save.

---

## Technical

### Components
- `src/components/Migrar/screens/Team/LineUp/WalkinAndOnline/WalkinAndOnlineTabs.jsx` — orchestrator.
- `WalkinFormScreen.jsx`, `OnlineFormScreen.jsx` — sub-forms.
- `Migrar/HeaderScreen/HeaderEditScreen`.

### State & contexts
- `useState`: `index`, `sendData`, `walkInForm`, `onlineForm`.
- `useContext(AppContext)` — `app.locationId`.
- `useFetch`, `HandlerApp`.

### Endpoints consumed
| Verb | Route | When | Notes |
|-------|------|--------|-------|
| POST | `team/barbers/lineup/walkin-online` | Submit | Body `{online_form, walkin_form}`. |

Each sub-form loads the current list from the backend on its own.

### External dependencies
- `react-router-dom`.
- `react-i18next`.

### Implementation notes
- Author: Victor Duran, 2025-02-01 (version 1.1.0).
- Cross-links: [[Booking Lineup]], [[Barbers List]].
