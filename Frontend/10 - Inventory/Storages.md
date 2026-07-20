---
title: Storages
tags: [barberlytics, frontend, inventory, feature]
updated: 2026-07-20
type: feature
---
# Storages

## Route

`/inventory/storages` — listing
`/inventory/storages/view/:id` — view
`/inventory/storages/create` — create
`/inventory/storages/edit/:id` — edit

## Functional

### Description
CRUD of storages (warehouses). They represent physical places where inventory is kept and are linked to products and locations.

### Flows
1. Listing: `GET inventory/storages`.
2. Standard actions: view/update/delete/active/inactive/refresh.
3. Form: name, type (storage_type), country/state/city, address, zip code, delivery time.
4. `POST inventory/storages` / `PUT inventory/storages/:id`.

**Alternative flows / edge cases**
- Params `?action=getParamsUpdate`: storage types, countries, locations, barbers.
- Cascade country → states → cities.

### Roles with access
- `inventory/storages` in `app.permissions`.

### Sub-features / actions
- Storage CRUD, activate/deactivate.

---

## Technical

### Components
- `src/components/pages/Storages/Storages.jsx` — listing.
- `src/components/pages/Storages/StoragesForms.jsx` — create/edit.
- `src/components/pages/Storages/StoragesView.jsx` — detail.
- `src/utils/BoldSelectValidated.jsx`.
- `react-data-table-component`.

### State & contexts
- `useState`: `data`, `formData` (storage_name, storage_type, country/state/city_code, storage_address, storage_zipcode, storage_delivery_time), params, `permissions`, `menus`.
- `useContext(AppContext)` — `app.permissions`, `app.menus`.
- `react-hook-form`.
- Hooks: `useFetch`, `HandlerApp`.

### Endpoints consumed
| Verb | Path | When | Notes |
|-------|------|--------|-------|
| GET | `inventory/storages` | Listing | — |
| GET | `inventory/storages/:id` | View / Edit | — |
| GET | `inventory/storages?action=getParamsUpdate` | On opening the form | Params. |
| POST | `inventory/storages` | Create | — |
| PUT | `inventory/storages/:id` | Edit / active / inactive | Toggle body `{action:'updateStatus', status}`. |
| DELETE | `inventory/storages/:id` | Delete | — |

### External dependencies
- MUI (`TextField`), `react-hook-form`, `react-i18next`.

### Implementation notes
- It is referenced in the Advanced tab of [[Product Form]] to assign the physical location.
- Cross-links: [[Products]], [[Product Form]].
