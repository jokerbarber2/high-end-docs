---
title: Companies
tags: [barberlytics, frontend, companies-locations, feature]
updated: 2026-07-20
type: feature
---
# Companies

## Route

`/companies`

## Functional

### Description
Listing of companies. Each company represents the legal/corporate entity of the barbershop. An admin user can have access to several.

### Flows
1. On entry it loads `GET companies` and renders `TableCompanies` with columns: name, identification, phone, status (chip), actions.
2. Per-row actions (depend on permissions): view (`/companies/view/:id`), update (`/companies/edit/:id`), delete, active/inactive, refresh.
3. Search by id, name, phone, or identification.
4. `HeaderScreen` with title and description without actions (`actions=[]` in the current code).

**Alternative flows / edge cases**
- The create button is not exposed from the header in the current state (the form is reached via other flows such as onboarding or from the `menus["Company"]` submenu).
- Delete calls `DELETE companies/:id`.

### Roles with access
- `companies` in `app.permissions`. Normally Owner/Admin.

### Sub-features / actions
- View, edit, delete a company.
- Activate/deactivate a company.

---

## Technical

### Components
- `src/components/Migrar/screens/Companies/Companies.jsx` — main screen.
- `src/components/Migrar/screens/Companies/TableCompanies.jsx` — table with actions.
- `src/components/Migrar/HeaderScreen/HeaderScreen.jsx`.
- `react-data-table-component`.

### State & contexts
- `useState`: `data`, `menus`, `permissions`.
- `useContext(AppContext)` — `app.permissions`, `app.menus`.
- Hooks: `useFetch`, `HandlerApp`.

### Endpoints consumed
| Verb | Path | When | Notes |
|-------|------|--------|-------|
| GET | `companies` | On mount | — |
| DELETE | `companies/:id` | Delete | — |
| PUT | `companies/:id` | Active/inactive | Body `{action:'updateStatus', status}`. |

### External dependencies
- `react-data-table-component`, `react-i18next`.

### Implementation notes
- The component reads `parent="Company"`, but in AppContext the menus come under that key as well — don't confuse them.
- Cross-links: [[Company Form]], [[Company View]], [[Locations]].
