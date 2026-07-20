---
title: Suppliers
tags: [barberlytics, frontend, inventory, feature]
updated: 2026-07-20
type: feature
---
# Suppliers

## Route

`/inventory/suppliers` — listing
`/inventory/suppliers/view/:id` — view
`/inventory/suppliers/create` — create
`/inventory/suppliers/edit/:id` — edit

## Functional

### Description
CRUD of product suppliers. Suppliers include tax data, location, contact, and delivery time.

### Flows
1. Listing: `GET inventory/suppliers`.
2. Actions: view/update/delete/active/inactive/refresh (standard pattern).
3. Form: name, identification type, number, phone/ext, website, address, country/state/city, delivery time, linked company.
4. `POST inventory/suppliers` / `PUT inventory/suppliers/:id`.

**Alternative flows / edge cases**
- Dynamic params (`?action=getParamsUpdate`): identification types, countries.
- Cascade country → states → cities (uses `HandlerCountriesStatesCities`).

### Roles with access
- `inventory/suppliers` in `app.permissions`.

### Sub-features / actions
- Supplier CRUD, activate/deactivate.

---

## Technical

### Components
- `src/components/pages/Suppliers/Suppliers.jsx` — listing.
- `src/components/pages/Suppliers/SuppliersForms.jsx` — create/edit.
- `src/components/pages/Suppliers/SuppliersView.jsx` — detail.
- `src/utils/BoldSelect.jsx`, `src/utils/BoldSelectValidated.jsx`.
- `react-data-table-component`.

### State & contexts
- `useState`: `data`, `formData` (company_id, supplier_name, id type, number, phone, website, address, delivery_time, country/state/city_code), params, `permissions`, `menus`.
- `useContext(AppContext)` — `app.permissions`, `app.menus`.
- `react-hook-form`.
- Hooks: `useFetch`, `HandlerApp`.

### Endpoints consumed
| Verb | Path | When | Notes |
|-------|------|--------|-------|
| GET | `inventory/suppliers` | Listing | — |
| GET | `inventory/suppliers/:id` | View / Edit | — |
| GET | `inventory/suppliers?action=getParamsUpdate` | On opening the form | Params. |
| POST | `inventory/suppliers` | Create | — |
| PUT | `inventory/suppliers/:id` | Edit / active / inactive | Toggle body `{action:'updateStatus', status}`. |
| DELETE | `inventory/suppliers/:id` | Delete | — |

### External dependencies
- MUI (`TextField`), `react-hook-form`, `react-i18next`.

### Implementation notes
- `parent = "Services"` in the state — inherited copy-paste.
- Cross-links: [[Products]], [[Product Form]].
