---
title: Brands
tags: [barberlytics, frontend, inventory, feature]
updated: 2026-07-20
type: feature
---
# Brands

## Route

`/inventory/brands` — listing
`/inventory/brands/view/:id` — view
`/inventory/brands/create` — create
`/inventory/brands/edit/:id` — edit

## Functional

### Description
CRUD of product brands. They are consumed in the product form as a selector.

### Flows
1. Listing: `GET inventory/brands` in a `DataTable`.
2. Per-row actions: view (`/inventory/brands/view/:id`), update (`/inventory/brands/edit/:id`), delete (`DELETE inventory/brands/:id`), active/inactive (toggle).
3. Text search.
4. Form: single `brand_name` field.
5. Create: `POST inventory/brands`; edit: `PUT inventory/brands/:id`.

**Alternative flows / edge cases**
- Manual refresh from the table.

### Roles with access
- `inventory/brands` in `app.permissions`.

### Sub-features / actions
- Create, view, edit, delete, activate/deactivate a brand.

---

## Technical

### Components
- `src/components/pages/Brands/Brands.jsx` — listing.
- `src/components/pages/Brands/BrandsForms.jsx` — create/edit.
- `src/components/pages/Brands/BrandsView.jsx` — detail.
- `react-data-table-component`.
- `src/utils/BoldSelect.jsx`.

### State & contexts
- `useState`: `data`, `permissions`, `menus`, `filters`, `filterText`, `formData`.
- `useContext(AppContext)` — `app.permissions`, `app.menus`.
- `react-hook-form`.
- Hooks: `useFetch`, `HandlerApp`.

### Endpoints consumed
| Verb | Path | When | Notes |
|-------|------|--------|-------|
| GET | `inventory/brands` | Listing | — |
| GET | `inventory/brands/:id` | View / Edit | — |
| GET | `inventory/brands?action=getParamsUpdate` | On opening the form | — |
| POST | `inventory/brands` | Create | — |
| PUT | `inventory/brands/:id` | Edit / active / inactive | Toggle uses body `{action:'updateStatus', status}`. |
| DELETE | `inventory/brands/:id` | Delete | — |

### External dependencies
- MUI (`TextField`), `react-hook-form`, `react-i18next`.

### Implementation notes
- The component registers `parent = "Services"` in the menus state — likely copy-paste; the real module is Inventory.
- Cross-links: [[Products]], [[Product Form]].
