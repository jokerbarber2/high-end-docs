---
title: Team Activate
tags: [barberlytics, frontend, team, feature]
updated: 2026-07-20
type: feature
---
# Team Activate

## Route

`/team/activate`

## Functional

### Description
Allows activating/deactivating team members (barbers and managers) within the selected location. It is the interface for linking a business user to a specific branch without having to recreate them.

### Sub-tabs
1. **Barbers** (`BarbersActivateScreen`) — available barbers and their active state per location.
2. **Managers** (`ManagersActivateScreen`) — available managers/receptionists and their state.

### Flows
1. `?tab=` or `screen` is read from the params for the initial tab.
2. Each sub-tab loads the team list and shows its state per location.
3. Toggle → calls the matching endpoint to activate/deactivate at the location (`team/barbers/*/active`, `*/inactive`, or the `team/managers/*` equivalents).

**Alternative flows / edge cases**
- Requires access from [[Barbers List]] with an active `locationId` (that is where the "Active team" option is filtered).

### Roles with access
- Requires `app.permissions["team/barbers"].includes("update")` and a selected `app.locationId`.

### Sub-features / actions
- Toggle active per barber.
- Toggle active per manager/receptionist.

---

## Technical

### Components
- `src/components/Migrar/screens/Team/TeamActivate/ActivateTabs.jsx` — orchestrator.
- `BarbersActivateScreen.jsx`, `ManagersActivateScreen.jsx` — sub-tabs.
- `Migrar/HeaderScreen/HeaderEditScreen`.
- `atoms/Tabs/TabsNavigationsList`.

### State & contexts
- `useState`: `actions`, `activeTab`.
- `useSearchParams` — `tab` parameter.
- `useParams` — `screen` parameter.

### Endpoints consumed
Each sub-tab calls its own endpoints (activate/deactivate per barber/manager). See [[Barber View]] for the `PUT team/barbers/:id/active` and `/inactive` pattern.

### External dependencies
- `react-router-dom`.
- `react-i18next`.

### Implementation notes
- Very thin component; all the logic lives in the sub-tabs.
- Cross-links: [[Barbers List]], [[Barber View]].
