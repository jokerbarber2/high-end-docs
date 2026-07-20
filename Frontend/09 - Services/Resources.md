---
title: Resources
tags: [barberlytics, frontend, services, feature]
updated: 2026-07-20
type: feature
---
# Resources

## Route

`/services/resources` — listing.
`/services/resources/view/:id` — view (note: in practice it opens as a modal from the listing via `openView`).
`/services/resources/create` — creation (modal from the listing).
`/services/resources/edit/:id` — editing (modal from the listing).

## Functional

### Description
Resources are physical or logical elements that are consumed or required to provide a service (e.g., chair, booth, tool). They are linked to services in the Advanced tab of [[Service Form]]. The listing and CRUD live at the location level.

### Flows
1. On entry it validates that `app.locationId` exists. If not, it shows an alert and does not load data.
2. Loads `GET services/resources?location=<id>` and shows the table.
3. The "+" button or menu opens `ResourcesForm` as a MUI Modal to create a resource.
4. The view action opens `ResourcesView` as a MUI Modal.
5. The update action opens the same `ResourcesForm` with preloaded data.
6. The delete action calls `DELETE services/resources/:id`.
7. Active/inactive toggle: `PUT services/resources/:id` with `{action:'updateStatus', status: 0|1}`.

**Alternative flows / edge cases**
- Search by name or id.
- No location: alert and empty data.
- The `NavLink` subnavs are generated from `app.menus['Services']`.

### Roles with access
- Requires permissions in `app.permissions["services/resources"]` (view/create/update/delete/active).

### Sub-features / actions
- Create resource (modal).
- View resource (modal).
- Edit resource (modal).
- Activate/deactivate.
- Delete.

---

## Technical

### Components
- `src/components/pages/Resources/Resources.jsx` — listing + modal integration.
- `src/components/pages/Resources/ResourcesForm.jsx` — form in a MUI Modal.
- `src/components/pages/Resources/ResourcesView.jsx` — detail in a MUI Modal.
- `react-data-table-component` for the table.

### State & contexts
- `useState`: `data`, `permissions`, `menus`, `filters`, `open`, `openView`, `levelId`, `levelIdView`, `filterText`, `resetPaginationToggle`, `formData`, `title`.
- `useContext(AppContext)` — `app.permissions`, `app.menus`, `app.locationId`, `app.location`.
- Hooks: `useFetch`, `HandlerApp`.
- `react-hook-form` inside the form.

### Endpoints consumed
| Verb | Path | When | Notes |
|-------|------|--------|-------|
| GET | `services/resources?location=` | On mount / refresh | — |
| GET | `services/resources/:id` | Open view or edit | — |
| POST | `services/resources` | Create | — |
| PUT | `services/resources/:id` | Edit / activate / deactivate | Body differs per action. |
| DELETE | `services/resources/:id` | Delete | — |

### External dependencies
- MUI (`Modal`, `TextField`, `IconButton`, `Box`, `Typography`), `react-hook-form`, `react-i18next`.

### Implementation notes
- Although the router exposes the `create/edit/view` routes, the current UI opens the forms as modals from the listing. The routes remain accessible.
- Type/location filters are commented out in the markup (technical debt).
- Cross-links: [[Services List]], [[Service Form]] (the Advanced tab consumes these resources).
