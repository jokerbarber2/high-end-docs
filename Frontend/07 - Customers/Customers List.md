---
title: Customers List
tags: [barberlytics, frontend, customers, feature]
updated: 2026-07-20
type: feature
---
# Customers List

## Route

`/customers`

## Functional

### Description
Main list of the barbershop's customers. It lets you see all customers with key metrics (LTV, type, appointments), filter them by behavioral segment, search, bulk-import them via Excel, and export them.

### Flows
1. On entry, all customers of the business/location are loaded from `GET customers`.
2. The user sees a table with photo, name, location, type (colored chip), LTV, phone, email, appointment count, and actions.
3. A top `NavbarFilter` allows filtering by type: All, New, Retention, Repeat, VIP, Pre-churn, Churn, Recovered, Block.
4. Text search (id, name, phone, location, or email).
5. The "Create" button opens `/customers/create`. The "view" action navigates to `/customers/:id`, "update" to `/customers/edit/:id`, and "delete" opens a confirmation modal.

**Alternative flows / edge cases**
- No data: shows `EmptyState` with a create-customer CTA.
- Import Clients: navigates to `/customers/import` (requires the `import` permission).
- Export Clients: downloads xlsx from `download-customers?filter={customerType}`, respecting the active filter (requires `download`).
- Delete: confirms via `CentralModal` and calls `DELETE customers/:id`.

### Roles with access
Depends on `app.permissions["customers"]`. All profiles can view if they have `view`. Buttons and actions are hidden if their profile lacks `create`/`update`/`delete`/`import`/`download`.

- **Owner** (profile 1/3) — yes (full CRUD by default).
- **Admin** (profile 2/4) — yes.
- **Manager** (profile 4) — yes.
- **Receptionist** (profile 7) — yes (frequent).
- **Barber commission** (profile 5) — partial (depending on configured permissions).
- **Barber rent** (profile 6) — partial.

### Sub-features / actions
- Filter by customer type (chip).
- Search by text (Enter or Search button).
- Import (navigates to the import wizard).
- Export (downloads xlsx blob applying the current filter).
- Create customer.
- View, edit, delete customer.

---

## Technical

### Components
- `src/components/Migrar/screens/Customers/Customers.jsx` — main screen.
- `src/components/Migrar/HeaderScreen/HeaderScreen.jsx` — header with title, description, and actions (import/export/create).
- `src/components/Migrar/componentes/filter/NavbarFilter.jsx` — filter by type.
- `src/components/Migrar/componentes/emptyState/EmptyState.jsx` — empty state.
- `src/components/atoms/CentralModal/CentralModal.jsx` + `CentralModalBody` — delete confirmation modal.
- `react-data-table-component` `DataTable` — table with pagination.

### State & contexts
- `useState`: `data`, `dataFilter`, `actions`, `permissions`, `customerType`, `filterText`, `optionsVisible`, `id`, `filterOption`, `showResult`, `resetPaginationToggle`.
- `useContext(AppContext)` — for `app.permissions`, `app.profile`, `app.company`, `app.locationId`.
- Hooks: `useFetch()` (api.get / api.deleteMethod), `HandlerApp()` (loader, chips, response handling, `actionsCustomers`, `tableRowEditProps`).

### Endpoints consumed
| Verb | Route | When | Notes |
|-------|------|--------|-------|
| GET | `customers` | On mount | Customer list. |
| DELETE | `customers/:id` | Confirm delete | Deletes customer. |
| GET | `${env.urlBackend}/download-customers?filter={type}` | Export action | Returns an xlsx blob. Uses direct `fetch` with `Authorization`, `Profile`, `Company`, `Location` headers. |

### External dependencies
- `react-data-table-component` for the table.
- `react-i18next` for translations (`customers.*`).
- File download via `URL.createObjectURL(blob)`.

### Implementation notes
- The `filter_options` filter is duplicated in the component (one in a `useEffect` and another as a constant); consider consolidating.
- When applying a search, the active `customerType` is respected.
- The `handleResponse` logic for downloads supports JSON, HTML, and xlsx; it throws an error for other types.
- Cross-links: [[Customer Form]], [[Customer View (Tabs)]], [[Import Customers]], [[Customer Family (Known)]].
