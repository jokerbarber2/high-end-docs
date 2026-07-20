---
title: Services List
tags: [barberlytics, frontend, services, feature]
updated: 2026-07-20
type: feature
---
# Services List

## Route

`/services`

## Functional

### Description
Main screen of the services module. It contains three tabs (Categories, Services, Combos) and a `HeaderScreen` with contextual actions to create services/categories/combos, activate services in the location, and reorder the line up.

### Flows
1. On entry it loads services (`GET services`), categories (inside the categories tab), and combos (`GET services-combo?service_combo=1`).
2. The user sees the tabs: **Categories** (default), **Services**, **Combos**. The active tab is controlled by `location.state.screen`.
3. Each tab has a location filter (only if `app.locationId === ""`), a category filter, and a text search.
4. The header `+` button shows dynamic options: Create service, Create category, Create combo, Booking line up, Activate service.
5. Per-row actions: view (`/services/view/:id`), update (`/services/edit/:id`), delete (confirmation modal), active/inactive (toggle).

**Alternative flows / edge cases**
- If `app.locationId !== ""` (location selected), the Booking Line up and Activate Service actions appear.
- If the list is empty, `EmptyState` is shown with a CTA to create the first service.
- Delete opens a `CentralModal` confirmation and runs `DELETE services/:id`.
- Changing active/inactive status uses `PUT services/:id` with `{action:'updateStatus', status: 0|1}`.
- Service search: name, id, description, price, category.

### Roles with access
All profiles with `view` in `app.permissions["services"]`. Buttons hidden based on permissions:
- **Owner / Admin / Manager (1/2/3/4)** — full CRUD.
- **Receptionist (7)** — per configured permissions.
- **Barber (5/6)** — normally only `view` or no access.

### Sub-features / actions
- "Categories" tab — see [[Services Categories]] (embedded).
- "Services" tab — main listing in a `DataTable`.
- "Combos" tab — combos listing, see [[Service Combos]].
- Create service, category, combo (per permissions).
- Go to Booking Line up ([[Services Lineup]]) or Categories Booking Line up ([[Categories Booking Lineup]]).
- Activate/deactivate services per location ([[Activate Service (Location)]]).

---

## Technical

### Components
- `src/components/Migrar/screens/Services/ServicesList/ServicesTabs.jsx` — container with `HeaderScreen` + `TabsNavigationsList`.
- `src/components/Migrar/screens/Services/ServicesList/Services.jsx` — "Services" tab (table).
- `src/components/Migrar/screens/Services/ServicesList/ServicesCombo.jsx` — "Combos" tab (table).
- `src/components/Migrar/screens/Services/ServicesCategories/ServicesCategories.jsx` — "Categories" tab (cards).
- `src/components/atoms/Tabs/TabsNavigationsList.jsx` — tab navigation.
- `src/components/Migrar/HeaderScreen/HeaderScreen.jsx` — header.
- `react-data-table-component` for the tables.

### State & contexts
- `useState`: `options` (header actions), `data`, `dataFilter`, `filters` (categories/taxes), `filterText`, `openModal`, `selectedId`, `locations`, `menus`, `permissions`, `showResult`.
- `useContext(AppContext)` — `app.permissions`, `app.locationId`, `app.locations`, `app.profile`, `app.menus`.
- Hooks: `useFetch` (`api.get`, `api.put`, `api.deleteMethod`), `HandlerApp` (loader, actions2, ChipActive, formatCurrency, tableRowEditProps).
- `useLocation()` to read the initial `screen`.

### Endpoints consumed
| Verb | Path | When | Notes |
|-------|------|--------|-------|
| GET | `services` | On mount Services tab | Lists services (or filtered by location from AppContext). |
| GET | `services/services-locations/filter?location_id=&service_combo=0` | Change location filter in Services tab | Returns `servicelocation_active`. |
| GET | `services-combo?service_combo=1` | On mount Combos tab | Lists combos. |
| GET | `services/services-locations/filter?service_combo=1` | Location filter Combos tab | — |
| PUT | `services/:id` | Toggle active/inactive | Body `{action:'updateStatus', status}`. |
| DELETE | `services/:id` | Confirm delete | — |

### External dependencies
- `react-data-table-component`, `react-i18next`, MUI (indirectly via `HeaderScreen`).

### Implementation notes
- The combos tab uses `DELETE services/:id` (not `services-combo/:id`), inherited from the unified backend.
- Each listing replicates the filter/search logic; it could be extracted into a common hook.
- Cross-links: [[Service Form]], [[Service View]], [[Service Combos]], [[Services Categories]], [[Services Lineup]], [[Categories Booking Lineup]], [[Activate Service (Location)]].
