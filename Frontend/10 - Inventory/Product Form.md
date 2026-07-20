---
title: Product Form
tags: [barberlytics, frontend, inventory, feature]
updated: 2026-07-20
type: feature
---
# Product Form

## Route

`/products/create` — creation
`/products/edit/:id` — editing

## Functional

### Description
Wizard/tabs to create or edit a product. The structure changes depending on whether a location is selected: with no location it presents **General → Product Location → Advanced**; with a location it presents **General → Advanced**.

### Flows
1. `HeaderEditScreen` with a cancel option (modal).
2. General tab: name, description, image, price, category, subcategory, brand, supplier, initial stock, unit, taxes.
3. Product Location tab (business admin): assigns the product to locations with per-location stock and price.
4. Advanced tab: SKU, barcodes, min stock, storage, notes.
5. Bottom button: "Continue" while it is not the last tab, "Save" on the last one. Edit: always "Save" and sends everything.
6. Save: `POST app/products` (create) or `PUT app/products/:id` (edit). Redirects to `/products` with screen 1.

**Alternative flows / edge cases**
- Body assembled based on location:
  - With location: `{products_form, advance_form}`.
  - No location: `{products_form, product_location_form, advance_form}`.
- `maxIndex` stores the furthest tab reached.

### Roles with access
- Requires `create` or `update` in `app.permissions["products"]`.

### Sub-features / actions
- Upload the product image.
- Assign to categories/subcategories.
- Define per-location stock (business).
- Save/Cancel with confirmation.

---

## Technical

### Components
- `src/components/pages/Products/ProductsForm/ProductsFormTabs.jsx` — container.
- `src/components/pages/Products/ProductsForm/ProductsForm.jsx` — General tab.
- `src/components/pages/Products/ProductsForm/ProductsFormAvanced.jsx` — Advanced tab.
- `src/components/pages/Products/ProductsForm/ProductLocationForm.jsx` — Product Location tab.
- `src/components/pages/Products/ProductsForm/Product.css` — styles.
- `src/components/Migrar/HeaderScreen/HeaderEditScreen.jsx`.
- `src/components/atoms/Tabs/TabsNavigationForm.jsx` — wizard.

### State & contexts
- `useState`: `actions`, `screens`, `index`, `maxIndex`, `maxIndexForm`, `sendForm`, `sendData`, `productId`, `generalForm`, `locationForm`, `advanceForm`.
- `useContext(AppContext)` — `app.locationId`, `app.profile`.
- `useMemo` (`actionCalculate`) to build the tabs.

### Endpoints consumed
| Verb | Path | When | Notes |
|-------|------|--------|-------|
| POST | `app/products` | Create | Body with the aggregated forms. |
| PUT | `app/products/:id` | Edit | Same. |

### External dependencies
- `react-hook-form`, `react-i18next`, MUI.

### Implementation notes
- The pattern follows exactly that of [[Service Form]] (`sendForm`/`sendData`, `SEND|<random>`).
- Cross-links: [[Products]], [[Product View]], [[Add Products to Locations]].
