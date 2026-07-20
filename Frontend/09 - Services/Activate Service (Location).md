---
title: Activate Service (Location)
tags: [barberlytics, frontend, services, feature]
updated: 2026-07-20
type: feature
---
# Activate Service (Location)

## Route

`/services/location/activate-service`

## Functional

### Description
Screen to activate or deactivate existing services in the current location (`app.locationId`). It presents a listing with a switch for each service.

### Flows
1. `GET services/locations/active-service` is executed, returning all services with `service_active_in_location` for the location in context.
2. The local `serviceStatus` state is built with the ones currently active.
3. The user toggles switches; the state updates in memory.
4. Save sends `PUT services/locations/active-service/:locationId` with `{services: [{service_id, servicelocation_id}, ...]}` (only the active ones) and redirects to `/services` (`state.screen = 1`).
5. `HeaderEditScreen` allows canceling with a confirmation modal.

**Alternative flows / edge cases**
- Empty state: if there are no services it shows `EmptyState` with a CTA to create a service.
- The screen reloads automatically on changes to `app.locationId`.

### Roles with access
- Appears as an action in the header of [[Services List]] only if `app.permissions["services/services-locations"]` includes `update` and there is a `locationId`.

### Sub-features / actions
- Switch per service.
- Save/Cancel.

---

## Technical

### Components
- `src/components/Migrar/screens/Services/ServicesActive/ServicesActivateForm.jsx` — screen.
- `src/components/Migrar/HeaderScreen/HeaderEditScreen.jsx` — header + modal.
- `src/components/CardWithSwitch/CardWithSwitch.jsx` — card with a switch per service.
- `src/components/Migrar/componentes/emptyState/EmptyState.jsx`.

### State & contexts
- `useState`: `data`, `serviceStatus`, `showResult`.
- `useContext(AppContext)` — `app.locationId`.
- Hooks: `useFetch`, `HandlerApp`, `react-hook-form` (although only `handleSubmit` is used).

### Endpoints consumed
| Verb | Path | When | Notes |
|-------|------|--------|-------|
| GET | `services/locations/active-service` | On mount / location change | Returns all services with their per-location status. |
| PUT | `services/locations/active-service/:locationId` | On save | Body `{services: [{service_id, servicelocation_id}]}` — only the active ones. |

### External dependencies
- `react-i18next`, `react-hook-form`.

### Implementation notes
- Sends only the IDs of the services that remain active; the backend infers the inactive ones by omission.
- Cross-links: [[Services List]], [[Service Form]] (to create services).
