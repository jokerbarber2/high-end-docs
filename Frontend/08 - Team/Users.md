---
title: Users
tags: [barberlytics, frontend, team, feature]
updated: 2026-07-20
type: feature
---
# Users

## Route

- `/team/users` — listing.
- `/team/users/view/:id` — view.
- `/team/users/create` — create.
- `/team/users/edit/:id` — edit.

## Functional

### Description
Alternate listing of team members (all profiles), designed as a flat table with the columns name/company/location/profile/phone/email. It serves as the classic maintenance screen from before [[Barbers List]] with tabs existed. It currently coexists with Barbers List.

### Flows
1. `GET team/users` → table with photo or initials, name, company, location, profile, phone, email.
2. Filters by company and profile, plus text search.
3. Standard CRUD actions: create/view/update/delete/active/inactive/refresh.
4. `UsersForm` forms and `UsersView` view for create/edit/view.

**Alternative flows / edge cases**
- It does not use the same sophisticated header as Barbers List.
- The "search" button does not run real filtering (it uses `filterText` over `filteredItems` client-side).

### Roles with access
- Requires `app.permissions["team/users"]` with `view`/`create`/`update`/`delete`.

### Sub-features / actions
- Filter by profile or company.
- Search.
- Standard CRUD.

---

## Technical

### Components
- `src/components/pages/TeamMembers/Users.jsx` — listing.
- `src/components/pages/TeamMembers/UsersForm.jsx` — create/edit form.
- `src/components/pages/TeamMembers/UsersView.jsx` — view.
- `components/molecules/Header` — header.
- `react-data-table-component`.
- `utils/BoldSelect`.

### State & contexts
- `useState`: `data`, `permissions`, `menus`, `filters` (company, profile), `filterText`, `resetPaginationToggle`.
- `useContext(AppContext)`.
- `useFetch`, `HandlerApp` (`actions2`, `tableRowEditProps`, `getFiltersFromData`).

### Endpoints consumed
| Verb | Route | When | Notes |
|-------|------|--------|-------|
| GET | `team/users` | On mount | User list. |
| GET | `team/users/:id` | On mount view/edit | Detail. |
| POST | `team/users` | Submit create | — |
| PUT | `team/users/:id` | Submit edit / active / inactive | Body `{action, status}` for status. |
| DELETE | `team/users/:id` | Delete | — |

### External dependencies
- `react-data-table-component`.

### Implementation notes
- Coexists with [[Barbers List]]. In migrated projects it could be deprecated.
- Cross-links: [[Barbers List]], [[Barber Users (permissions & services)]].
