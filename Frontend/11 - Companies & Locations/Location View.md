---
title: Location View
tags: [barberlytics, frontend, companies-locations, feature]
updated: 2026-07-20
type: feature
---
# Location View

## Route

`/companies/locations/view/:id`

## Functional

### Description
Detail of a location with all its information and administrative actions (edit, block/unblock).

### Flows
1. `GET companies/locations/:id` on mount.
2. `HeaderViewScreen` with dynamic actions:
   - Update location (if `update` permission).
   - Block/Unlock based on `location_active` (if `active` permission) → `PUT companies/locations/:id/(active|inactive)` with `{location_active: 0|1}`.
3. Renders the image (`RoundImage`), fields (`ViewField`), and an additional info card (`CardInfo`).

**Alternative flows / edge cases**
- The active/inactive toggle uses dedicated `/active` and `/inactive` endpoints (unlike the listing, which uses `updateStatus`).
- The `active`/`inactive` action reloads the data after the change.

### Roles with access
- `companies/locations` in `app.permissions` (view/update/active).

### Sub-features / actions
- Edit location.
- Block/unblock location.

---

## Technical

### Components
- `src/components/Migrar/screens/Locations/NewLocationsView.jsx` — screen.
- `src/components/Migrar/HeaderScreen/HeaderViewScreen.jsx`.
- `src/components/Migrar/componentes/ViewField.jsx`.
- `src/components/Migrar/componentes/RoundImage.jsx`.
- `src/components/Migrar/componentes/CardInfo.jsx`.

### State & contexts
- `useState`: `title`, `location`, `options`.
- `useContext(AppContext)` — `app.permissions`.
- Hooks: `useFetch`, `HandlerApp`.
- `useParams` (`id`).

### Endpoints consumed
| Verb | Path | When | Notes |
|-------|------|--------|-------|
| GET | `companies/locations/:id` | On mount / after toggle | — |
| PUT | `companies/locations/:id/active` | Reactivate | Body `{location_active: 1}`. |
| PUT | `companies/locations/:id/inactive` | Block | Body `{location_active: 0}`. |

### External dependencies
- `react-i18next`.

### Implementation notes
- The toggle uses `PUT` with specific `active`/`inactive` routes, different from the `updateStatus` pattern of other entities.
- Cross-links: [[Locations]], [[Location Form]], [[Companies]].
