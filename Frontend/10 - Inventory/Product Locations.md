---
title: Product Locations
tags: [barberlytics, frontend, inventory, feature]
updated: 2026-07-20
type: feature
---
# Product Locations

## Route

`/configuration/locations/products` — listing
`/configuration/locations/products/view/:id` — view
`/configuration/locations/products/create` — create
`/configuration/locations/products/edit/:id` — edit

## Functional

### Description
Alternate CRUD for the product-location relationship. Unlike [[Add Products to Locations]] (which only activates/deactivates), this screen allows editing the product's detail in the location (stock, price, thresholds, etc.).

### Flows
1. Requires `app.locationId`. If there is none, it shows an alert.
2. Listing: `GET configuration/locations/products?location=<id>&action=frontendLocation`.
3. Standard actions: view/update/delete (delete disabled on the switch), active/inactive/refresh.
4. Its own form to edit the detail of a product in the location.

**Alternative flows / edge cases**
- This flow has author "PAULA" per a comment in Router.jsx.
- It is an administrative flow; it does not appear in the main menu of the products module.

### Roles with access
- `configuration/locations/products` in `app.permissions`.

### Sub-features / actions
- View, edit, activate/deactivate a product in the location.

---

## Technical

### Components
- `src/components/pages/ProductsLocation2/ProductLocation2.jsx` — listing.
- `src/components/pages/ProductsLocation2/ProductLocation2View.jsx` — detail.
- `src/components/pages/ProductsLocation2/ProductLocation2Form.jsx` — create/edit.
- `react-data-table-component`.

### State & contexts
- `useState`: `data`, `filteredItems`, `permissions`.
- `useContext(AppContext)` — `app.permissions`, `app.locationId`.
- Hooks: `useFetch`, `HandlerApp`.

### Endpoints consumed
| Verb | Path | When | Notes |
|-------|------|--------|-------|
| GET | `configuration/locations/products?location=&action=frontendLocation` | Listing | — |
| GET | `configuration/locations/products/:id` | View / Edit | — |
| POST | `configuration/locations/products` | Create | — |
| PUT | `configuration/locations/products/:id` | Edit / active / inactive | — |

### External dependencies
- `react-i18next`.

### Implementation notes
- The folder is named `ProductsLocation2` — the previous version was replaced.
- Cross-links: [[Products]], [[Add Products to Locations]], [[Locations]].
