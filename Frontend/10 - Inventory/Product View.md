---
title: Product View
tags: [barberlytics, frontend, inventory, feature]
updated: 2026-07-20
type: feature
---
# Product View

## Route

`/products/view/:id`

## Functional

### Description
Detailed view of a product with tabs. With no location it shows **General → Locations → Advanced**; with a location it shows **General → Advanced**.

### Flows
1. `HeaderViewScreen` with actions: Update, Delete, and (conditionally) Product barbershop active.
2. The data is loaded in `ProductsView` (`GET products/:id` — inside the component).
3. Delete opens a `CentralModal` → `DELETE products/:id` → redirects to `/products` screen 1.
4. The back button navigates to `/products` screen 0.

**Alternative flows / edge cases**
- Product barbershop active only if `products/locations` includes `active`, there is a `locationId`, and profile ≠ 5/6.

### Roles with access
- Requires `view` on `products`.

### Sub-features / actions
- General tab (`ProductsView`): base data.
- Locations tab (`ProductViewLocation`): stock/price per location.
- Advanced tab (`ProductsViewAvanced`): SKU, codes, min stock.
- Update / Delete.

---

## Technical

### Components
- `src/components/pages/Products/ProductsView/ProductsViewTabs.jsx` — container.
- `src/components/pages/Products/ProductsView/ProductsView.jsx` — General tab.
- `src/components/pages/Products/ProductsView/ProductsViewAvanced.jsx` — Advanced tab.
- `src/components/pages/Products/ProductsView/ProductViewLocation.jsx` — Locations tab.
- `src/components/Migrar/HeaderScreen/HeaderViewScreen.jsx`.
- `src/components/atoms/Tabs/TabsNavigationsList.jsx`.
- `src/components/atoms/CentralModal/CentralModal.jsx`.

### State & contexts
- `useState`: `openModal`, `options`, `actions`.
- `useContext(AppContext)` — `app.permissions`, `app.locationId`, `app.profile`.
- `useParams` (`id`, `screen`).
- Hooks: `useFetch`, `HandlerApp`.

### Endpoints consumed
| Verb | Path | When | Notes |
|-------|------|--------|-------|
| GET | `products/:id` | On mount (inside each tab) | — |
| DELETE | `products/:id` | Confirm delete | — |

### External dependencies
- `react-i18next`.

### Implementation notes
- Cross-links: [[Products]], [[Product Form]], [[Add Products to Locations]].
