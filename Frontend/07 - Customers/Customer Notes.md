---
title: Customer Notes
tags: [barberlytics, frontend, customers, feature]
updated: 2026-07-20
type: feature
---
# Customer Notes

## Route

- `/customer/notes` — listing.
- `/customer/notes/view/:id` — view.
- `/customer/notes/create` — creation.
- `/customer/notes/edit/:id` — editing.

## Functional

### Description
CRUD of notes associated with customers. Each note links a `customer_id` with a `company_id` and stores a text (`customernote_text`). There is also an alternate path to quickly create notes from the customer detail ([[Customer View (Tabs)]] → `BodyNoteModal`).

### Flows
1. **Listing**: `GET customer/notes` → table with id, customer name, company, and actions. Filter by company and text search.
2. **Create/edit** (`NotesForms`):
   - On mount, calls `GET customer/notes?action=getParamsUpdate` to obtain the customer and company catalogs.
   - If there is an `id`: `GET customer/notes/:id` and preloads.
   - Submit: `POST customer/notes` (create) or `PUT customer/notes/:id` (update) → redirects to `/customer/notes`.
3. **View** (`NotesView`): read-only.
4. Standard actions: view / update / delete / active / inactive / refresh.

**Alternative flows / edge cases**
- The listing uses the `child-menu` with `menus[parent]` for secondary navigation in the "Customers" section.
- `deleteRow` calls `DELETE customer/notes/:id`.
- `optionRequest` (active/inactive) calls `PUT customer/notes/:id` with `{action: 'updateStatus', status}`.

### Roles with access
- Requires `app.permissions["customer/notes"]` with `view`/`create`/`update`/`delete`/`active`/`inactive`.

### Sub-features / actions
- Filter by company.
- Search by text.
- Create, edit, view, delete.

---

## Technical

### Components
- `src/components/pages/Notes/Notes.jsx` — listing.
- `src/components/pages/Notes/NotesForms.jsx` — create/edit form.
- `src/components/pages/Notes/NotesView.jsx` — view.
- `react-data-table-component` `DataTable`.
- `utils/BoldSelect`, `BoldSelectValidated`.
- `@mui/material` `TextField`.

### State & contexts
- `useState`: `data`, `permissions`, `menus`, `filters`, `filterText`, `resetPaginationToggle`, `formData` (form).
- `useContext(AppContext)`.
- `useFetch`, `HandlerApp`.
- `react-hook-form` (`useForm`).

### Endpoints consumed
| Verb | Route | When | Notes |
|-------|------|--------|-------|
| GET | `customer/notes` | On mount, list | Full list. |
| GET | `customer/notes` (with `action=getParamsUpdate`) | On mount, form | Fetches customers and companies. |
| GET | `customer/notes/:id` | On mount, edit | Detail. |
| POST | `customer/notes` | Create submit | Creates note. |
| PUT | `customer/notes/:id` | Edit submit / active / inactive | Updates. |
| DELETE | `customer/notes/:id` | Delete | Deletes. |

### External dependencies
- `react-data-table-component`.
- `@mui/material`.
- `react-hook-form`.

### Implementation notes
- The text "En esta sección podrás tener todo el control de tus productos." is hardcoded — it appears to be copied from another screen (minor bug/debt).
- There is a second notes screen invoked from [[Customer View (Tabs)]] (`BodyNoteModal`) that uses `customers/notes` with separate permissions.
- Cross-links: [[Customer View (Tabs)]], [[Customer Reputation]].
