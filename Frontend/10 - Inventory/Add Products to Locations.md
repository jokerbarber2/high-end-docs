---
title: Add Products to Locations
tags: [barberlytics, frontend, inventory, feature]
updated: 2026-07-20
type: feature
---
# Add Products to Locations

## Route

`/products/add`

## Functional

### Description
Screen equivalent to [[Activate Service (Location)]] but for products. It allows activating/deactivating products in the current location (`app.locationId`) via switches.

### Flows
1. If there is no `locationId`, it redirects to `/products`.
2. Loads `GET products-company` (all products with `product_active_in_location`).
3. Derives the local `locationStatus` state with the active products.
4. The user toggles switches on each `CardWithSwitch`.
5. Save sends `PUT products-company/:locationId` with `{products: [{product_id}, ...]}` (only the active ones). Redirects to `/products` screen 0.

**Alternative flows / edge cases**
- Automatic change when `app.locationId` changes.

### Roles with access
- Appears as an action in the header of [[Products]] only if `products/locations` includes `active`, there is a `locationId`, and profile ≠ 5/6.

### Sub-features / actions
- Toggle per product.
- Save/Cancel.

---

## Technical

### Components
- `src/components/pages/Products/ProductLocationsList/ProductAddlocationsTabs.jsx` — container with `HeaderEditScreen`.
- `src/components/pages/Products/ProductLocationsList/ProductAddLocation.jsx` — listing with switches.
- `src/components/CardWithSwitch/CardWithSwitch.jsx`.

### State & contexts
- `useState`: `data`, `productCount`, `locationStatus`.
- `useContext(AppContext)` — `app.locationId`, `app.profile`.
- Hooks: `useFetch`, `HandlerApp`.

### Endpoints consumed
| Verb | Path | When | Notes |
|-------|------|--------|-------|
| GET | `products-company` | On mount | Returns all products with their per-location status. |
| PUT | `products-company/:locationId` | Save | Body `{products: [{product_id}]}` (only the active ones). |

### External dependencies
- `react-i18next`.

### Implementation notes
- The listing uses `CardWithSwitch` (reused with Services Activate).
- Cross-links: [[Products]], [[Product Form]], [[Activate Service (Location)]].
