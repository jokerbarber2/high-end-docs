---
title: Services Categories
tags: [barberlytics, frontend, services, feature]
updated: 2026-07-20
type: feature
---
# Services Categories

## Route

Listing embedded in the "Categories" tab of [[Services List]].
`/services/categories/create` — creation
`/services/categories/edit/:id` — editing
Point view inside a modal (`CentralModalOptions`) from the listing.

## Functional

### Description
Categories that group services. Each category has a name, description, visibility (public/private), and contains a collection of services. They serve to organize booking and reports.

### Flows
1. When the Categories tab opens, `GET services/categories` is loaded.
2. Each category is shown as a `CardDropdown` with its services inside (`CategoriesCard`).
3. Clicking a service inside a category navigates to `/services/view/:id` or `/services/combo/view/:id` (if it has `service_combo = 1`).
4. Per-category options (dropdown menu):
   - View — opens a modal (`CentralModalOptions`) with details.
   - Update — navigates to `/services/categories/edit/:id`.
   - Delete — opens a `CentralModal` confirmation → `DELETE services/categories/:id`.
5. The special `Uncategorized` category only allows view.
6. Creation/editing: form with `name`, `description`, and a `visibility switch`. `POST /services/categories` (create) or `PUT /services/categories/:id` (edit). Redirects to `/services`.

**Alternative flows / edge cases**
- Filter by location (commented out in the code, but calls `services/categories/filterByLocation`).
- Search by name, id, or description.
- Empty state with a CTA to create the first category.

### Roles with access
- `view`/`create`/`update`/`delete` in `app.permissions["services/categories"]`.

### Sub-features / actions
- View category (modal).
- Create/edit category (dedicated form).
- Delete category (except Uncategorized).
- Reorder categories: see [[Categories Booking Lineup]].
- Navigate to individual services from each card.

---

## Technical

### Components
- `src/components/Migrar/screens/Services/ServicesCategories/ServicesCategories.jsx` — listing + view modal.
- `src/components/Migrar/screens/Services/ServicesCategories/ServicesCategoriesForms.jsx` — create/edit form.
- `src/components/atoms/Cards/DropdownCard/CardDropdown.jsx` — collapsible card per category.
- `src/components/atoms/Cards/Categories/CategoriesCard.jsx` — card per service within the category.
- `src/components/atoms/CentralModalOptions/CentralModalOptions.jsx` — details modal.
- `src/components/atoms/CentralModal/CentralModal.jsx` — delete confirmation.
- `src/components/Migrar/HeaderScreen/HeaderEditScreen.jsx` — form header.
- Inputs: `InputTextValidate`, `InputSwitch`.

### State & contexts
- `useState`: `data`, `dataByid`, `selectedId`, `dataFilter`, `filterText`, `showView`, `openModal`, `locations`, `categories`, `options`, `showResult`, `formData`.
- `useContext(AppContext)` — `app.permissions`, `app.locationId`, `app.locations`, `app.profile`, `app.menus`.
- `react-hook-form` in the form (`servicecategory_visibility` default 1).

### Endpoints consumed
| Verb | Path | When | Notes |
|-------|------|--------|-------|
| GET | `services/categories` | On mount listing | Each category includes a `services` array. |
| GET | `services/categories/filterByLocation?location_id=` | Filter (commented out in UI) | Returns categories per location. |
| GET | `services/categories/:id` | On mount edit | — |
| POST | `services/categories` | Create | — |
| PUT | `services/categories/:id` | Edit | — |
| DELETE | `services/categories/:id` | Delete | Blocked for "Uncategorized". |

### External dependencies
- `react-hook-form`, `react-i18next`, MUI (Divider).

### Implementation notes
- The location filter is commented out in the UI but the endpoint remains available.
- On create/edit it redirects to `/services` without specifying a screen — it falls to the default tab (Categories).
- Cross-links: [[Services List]], [[Categories Booking Lineup]], [[Service Form]].
