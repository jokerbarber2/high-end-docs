---
title: Taxes Group
tags: [barberlytics, frontend, settings, feature]
updated: 2026-07-20
type: feature
---
# Taxes Group

## Route

- `/configuration/taxesgroup` — listing.
- `/configuration/taxesgroup/view/:id` — detail.
- `/configuration/taxesgroup/create` — create.
- `/configuration/taxesgroup/edit/:id` — edit.

## Functional

### Description
Legacy view (based on `DataTable`) to manage tax groups. It coexists with `/sales-taxes` (which is the new version based on cards + modal). Both point to the same backend resource `configuration/taxesgroup` / `settings/taxesgroup`.

### Flows
1. The user goes to `/configuration/taxesgroup`.
2. It validates that `app.locationId` is selected (`handlerApp.showAlertLocation()` otherwise).
3. `GET configuration/taxesgroup?location=<id>` → returns groups with `taxes[]`.
4. They are listed in a `DataTable` with columns `id`, `taxgroup_name`, `tax_associated`, `action`.
5. Per-row actions (create, view, update, delete) via `handlerApp.actions()`.

**Alternative flows / edge cases**
- No location selected: `data = []` and shows an alert.
- The `create` button requires `permissions?.indexOf("create") !== -1`.
- The UI filters are commented out (dead code).

### Roles with access
- Depends on `app.permissions["configuration/taxesgroup"]`.

### Sub-features / actions
- View / create / edit / delete a group.
- Change active/inactive status.
- Refresh.

---

## Technical

### Components
- `src/components/pages/TaxesGroup/TaxesGroup.jsx` — listing.
- `src/components/pages/TaxesGroup/TaxesGroupForm.jsx` — create/edit.
- `src/components/pages/TaxesGroup/TaxesGroupView.jsx` — detail.
- `react-data-table-component`.

### State & contexts
- `AppContext` — `app.permissions`, `app.menus`, `app.locationId`.
- Local state: `data`, `permissions`, `menus`, `filterText`, `resetPaginationToggle`.

### Endpoints consumed
| Verb | Path | When | Notes |
|-------|------|--------|-------|
| GET   | `configuration/taxesgroup?location=<id>` | On mount and when location changes | — |
| PUT   | `configuration/taxesgroup/:id` | On status change | Sends `action: 'updateStatus'`. |
| DELETE| `configuration/taxesgroup/:id` | On delete | — |

### External dependencies
- `react-data-table-component`, `react-i18next`.

### Implementation notes
- **Duplicates functionality** with [[Sales Taxes]] (`TaxesScreen.jsx`). Debt: consolidate into a single view.
- The text "In this section you can have full control of your taxes." is hardcoded in Spanish.
- Cross-links: [[Sales Taxes]], [[Settings Root]].
