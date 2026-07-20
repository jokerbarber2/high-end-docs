---
title: Locations
tags: [barberlytics, frontend, companies-locations, feature]
updated: 2026-07-20
type: feature
---
# Locations

## Route

`/companies/locations`

## Functional

### Description
Listing of the business's locations. Each location is associated with a company and stores address, contact, language, currency, timezone, and gallery data.

### Flows
1. On entry it loads `GET companies/locations` and renders `TableLocations`.
2. `HeaderScreen` with a "Create location" button (visible if the user has `create` on `companies/locations`).
3. Per-row actions: view, update, delete, active/inactive, refresh.
4. Search by id, name, company, country, or address.

**Alternative flows / edge cases**
- The company and country filters are computed but not applied by default in the current UI.
- Delete requires confirmation in the handler's own logic.

### Roles with access
- `companies/locations` in `app.permissions`.

### Sub-features / actions
- Create location → [[Location Form]].
- View → [[Location View]].
- Edit → [[Location Form]].
- Activate / Deactivate (dedicated endpoint).
- Delete.

---

## Technical

### Components
- `src/components/Migrar/screens/Locations/NewLocations.jsx` — main screen.
- `src/components/Migrar/screens/Locations/TableLocations.jsx` — table.
- `src/components/Migrar/HeaderScreen/HeaderScreen.jsx`.

### State & contexts
- `useState`: `data`, `permissions`, `menus`, `filters` (country/company), `internData`, `filterText`.
- `useContext(AppContext)` — `app.permissions`, `app.menus`.
- Hooks: `useFetch`, `HandlerApp`.

### Endpoints consumed
| Verb | Path | When | Notes |
|-------|------|--------|-------|
| GET | `companies/locations` | On mount | — |
| PUT | `companies/locations/:id` | Active/inactive (from the table) | Body `{action:'updateStatus', status}`. |
| DELETE | `companies/locations/:id` | Delete | — |

### External dependencies
- `react-data-table-component`, `react-i18next`.

### Implementation notes
- The screen is named `NewLocations` (iterated version). The original file was replaced.
- Cross-links: [[Location Form]], [[Location View]], [[Companies]].
