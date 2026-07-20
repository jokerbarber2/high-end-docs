---
title: Products
tags: [barberlytics, frontend, inventory, feature]
updated: 2026-07-20
type: feature
---
# Products

## Route

`/products`

## Functional

### Description
Main screen of the inventory module. It presents two tabs (Products and Categories) and a `HeaderScreen` with contextual actions to create products/categories and activate products in the current location.

### Flows
1. On entry it loads the default tab (`state.screen = 0` → Products).
2. The "Products" tab runs `GET products`. It can be filtered by category, location (if `locationId === ""`), and a free-text search.
3. The "Categories" tab runs `GET products-categories` and shows each category as a card. Clicking navigates to `/categories/view/:id` ([[Product Categories]]).
4. Table actions: view (`/products/view/:id`), update (`/products/edit/:id`), delete (confirmation modal → `DELETE products/:id`).
5. The header shows dynamic actions:
   - Create product (requires `create` on `products`).
   - Create category (requires `create` on `products-categories`).
   - Activate products in barbershop (requires `active` on `products/locations`, a selected `locationId`, and profile ≠ 5/6). Navigates to `/products/add`.

**Alternative flows / edge cases**
- Location filter when business admin has no `locationId`: uses `GET products/filter?location_id=...` (returns `product_active` derived from the per-location status).
- Delete: `CentralModal` + `DELETE products/:id`.
- Empty state with a CTA to create the first product.

### Roles with access
- **Owner/Admin/Manager (1/2/3/4)** — full CRUD.
- **Receptionist** — per configured permissions.
- **Barber (5/6)** — do not see the "activate" action, generally only `view`.

### Sub-features / actions
- Products tab with filters + table.
- Categories tab with cards (see [[Product Categories]]).
- Create product, category.
- Activate products per location → [[Add Products to Locations]].
- View, edit, delete a product.

---

## Technical

### Components
- `src/components/pages/Products/ProductList/ProductsTabs.jsx` — container with `HeaderScreen` + `TabsNavigationsList`.
- `src/components/pages/Products/ProductList/Products.jsx` — Products tab (`DataTable`).
- `src/components/pages/Products/ProductList/Categories.jsx` — Categories tab (`CategoriesCard`).
- `src/components/atoms/Tabs/TabsNavigationsList.jsx`.
- `src/components/Migrar/HeaderScreen/HeaderScreen.jsx`.

### State & contexts
- `useState`: `data`, `dataFilter`, `filters` (categories/locations), `filterText`, `openModal`, `selectedId`, `locations`, `menus`, `permissions`, `showResult`.
- `useContext(AppContext)` — `app.permissions`, `app.locationId`, `app.locations`, `app.profile`, `app.menus`.
- Hooks: `useFetch`, `HandlerApp`.

### Endpoints consumed
| Verb | Path | When | Notes |
|-------|------|--------|-------|
| GET | `products` | On mount / location change | — |
| GET | `products/filter?location_id=` | Filter by location | — |
| GET | `products-categories` | On mount Categories tab | — |
| DELETE | `products/:id` | Confirm delete | — |

### External dependencies
- `react-data-table-component`, `react-i18next`.

### Implementation notes
- The "Product barbershop active" button only appears with a `locationId` present and profiles other than barber.
- Cross-links: [[Product Form]], [[Product View]], [[Product Categories]], [[Add Products to Locations]], [[Product Locations]].
