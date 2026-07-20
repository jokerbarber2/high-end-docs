---
title: Product Categories
tags: [barberlytics, frontend, inventory, feature]
updated: 2026-07-20
type: feature
---
# Product Categories

## Route

Listing embedded in the "Categories" tab of [[Products]] (`ProductList/Categories.jsx`).
`/categories/create` — creation
`/categories/edit/:id` — editing
`/categories/view/:id` — detail with product list
`/addProductsCategories/:id` — add existing products to the category
`/removeProductsCategories/:id` — remove products from the category

## Functional

### Description
CRUD of product categories. Each category groups products and appears in filters and reports. There is a reserved "Uncategorized" category with limited options.

### Flows
1. **Listing (Categories tab)**: `GET products-categories` → cards with image, name, product count, and price. Clicking a card navigates to `/categories/view/:id`.
2. **View (`CategoriesView`)**: loads `GET products-categories/:id`; shows a header with actions and a `DataTable` with the associated products.
   - Actions: Add products → `/addProductsCategories/:id`; Remove products → `/removeProductsCategories/:id`; Update → `/categories/edit/:id`; Delete → confirm + `DELETE products-categories/:id`.
   - If the name is "Uncategorized", Update and Delete are hidden.
3. **Create/Edit (`CategoriesForms`)**: name, description, image. `POST products-categories` (create) or `PUT products-categories/:id` (edit). Redirects to `/products` screen 1.
4. **AddProductsCategories**: lists all products (`GET products-categories/add/products/:id`) with the already-associated ones preselected; allows checking/unchecking and saving (final POST/PUT endpoint to be defined).
5. **RemoveProductsCategories**: lists the products currently in the category (`GET products-categories/remove/...`) to remove in batch.

**Alternative flows / edge cases**
- Filter by location: `GET products-categories/filter?location_id=` (used in the Categories tab of the listing).
- Uncategorized: Delete/Update hidden to avoid accidental deletion.
- Delete redirects to `/products` screen 1 (Categories tab).

### Roles with access
- `products-categories` in `app.permissions` (create/update/delete/view).

### Sub-features / actions
- Create/Edit/Delete category.
- Add existing products to a category (batch).
- Remove products (batch).
- View a category's products.

---

## Technical

### Components
- `src/components/pages/Products/ProductList/Categories.jsx` — listing tab inside Products.
- `src/components/pages/Products/ProductsCategories/CategoriesView.jsx` — detail + products table.
- `src/components/pages/Products/ProductsCategories/CategoriesForms.jsx` — create/edit.
- `src/components/pages/Products/ProductsCategories/AddProductsCategories.jsx` — selector of products to associate.
- `src/components/pages/Products/ProductsCategories/RemoveProductsCategories.jsx` — selector of products to remove.
- `src/components/pages/Products/ProductsCategories/CategorieStyle.css`.
- `src/components/atoms/Cards/Categories/CategoriesCard.jsx` — card used in the listing.
- `src/components/atoms/CentralModal/CentralModal.jsx` — delete confirmation.
- `src/components/Migrar/HeaderScreen/HeaderViewScreen.jsx` / `HeaderEditScreen.jsx`.
- `src/components/Migrar/BoldUploadImage/BoldUploadImage.jsx` — upload image.

### State & contexts
- `useState`: `data`, `dataFilter`, `title`, `description`, `optionsVisible`, `actions`, `modalType`, `filterText`, `rowsSelected`, `selectedIds`, `formData`, `showResult`.
- `useContext(AppContext)` — `app.permissions`, `app.locations`, `app.locationId`, `app.profile`.
- `react-hook-form`.
- Hooks: `useFetch`, `HandlerApp`.

### Endpoints consumed
| Verb | Path | When | Notes |
|-------|------|--------|-------|
| GET | `products-categories` | Listing | — |
| GET | `products-categories/filter?location_id=` | Location filter | — |
| GET | `products-categories/:id` | View + Edit | View includes a `products` array. |
| POST | `products-categories` | Create | — |
| PUT | `products-categories/:id` | Edit | — |
| DELETE | `products-categories/:id` | Delete | — |
| GET | `products-categories/add/products/:id` | Load available products | Returns `productcategory_active` for preselection. |
| GET | `products-categories/remove/...` | Load removable products | — |

### External dependencies
- `react-data-table-component`, `react-i18next`, MUI (`Avatar`, `Divider`).

### Implementation notes
- The add/remove endpoints expose lists for batch operations, but the final POST/PUT to persist the selection should be verified in `AddProductsCategories.jsx` (outside the read snippet).
- Uncategorized is filtered by exact name ("uncategorized") in `CategoriesView` — technical debt: better to use a flag from the backend.
- Cross-links: [[Products]], [[Product Form]], [[Subcategories]].
