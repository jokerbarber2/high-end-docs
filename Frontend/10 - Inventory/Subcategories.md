---
title: Subcategories
tags: [barberlytics, frontend, inventory, feature]
updated: 2026-07-20
type: feature
---
# Subcategories

## Route

`/inventory/subcategories/create` — creation
`/inventory/subcategories/edit/:id` — editing

Note: there is no dedicated listing in the router; subcategories are created/edited and then consumed from the product form.

## Functional

### Description
Form to create/edit subcategories. Each subcategory belongs to a product category and serves to classify products with greater granularity.

### Flows
1. On open, `GET inventory/subcategories?action=getParamsUpdate` is called to bring the available categories.
2. If there is an `:id`, `GET inventory/subcategories/:id` is called and the form is filled in.
3. The user fills in: category, name (English + Spanish), description (English + Spanish), image.
4. Submit: `POST inventory/subcategories` or `PUT inventory/subcategories/:id`. Redirects to `/inventory/subcategories`.

**Alternative flows / edge cases**
- Cancel: `nav(-1)` (goes back).
- The image is uploaded via `BoldFilesUpload`.

### Roles with access
- `inventory/subcategories` in `app.permissions`.

### Sub-features / actions
- Select parent category.
- Bilingual name and description.
- Upload image.

---

## Technical

### Components
- `src/components/pages/Subcategories/SubcategoriesForm.jsx` — single form.
- `src/utils/BoldSelect.jsx` — category selector.
- `src/utils/BoldFilesUpload.jsx` — upload image.
- MUI (`TextField`).

### State & contexts
- `useState`: `title`, `data`, `formData` (`category_id`, `subcategory_name`, `subcategory_description`, `subcategory_image`, `subcategory_slug`, `subcategory_num_products`), `categories`, `images`, `permissions`.
- `useContext(AppContext)` — `app.permissions`.
- Hooks: `useFetch`, `HandlerApp`.

### Endpoints consumed
| Verb | Path | When | Notes |
|-------|------|--------|-------|
| GET | `inventory/subcategories?action=getParamsUpdate` | On mount | Brings categories. |
| GET | `inventory/subcategories/:id` | Edit | — |
| POST | `inventory/subcategories` | Create | Body includes `subcategory_image` (array of images). |
| PUT | `inventory/subcategories/:id` | Edit | Same. |

### External dependencies
- MUI, `react-i18next`.

### Implementation notes
- This component uses the old pattern (`TextField` + manual state handling) instead of `react-hook-form`. A candidate for modernization.
- `nav("/inventory/subcategories")` on save, but that route is not defined in the Router — it probably redirects to `Error404`. Technical debt.
- Cross-links: [[Product Categories]], [[Products]].
