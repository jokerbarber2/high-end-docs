---
title: Company View
tags: [barberlytics, frontend, companies-locations, feature]
updated: 2026-07-20
type: feature
---
# Company View

## Route

`/companies/view/:id`

## Functional

### Description
Detail of a company: legal name, short name, tax identification, website, phone, country.

### Flows
1. `GET companies/:id` on mount.
2. `HeaderViewScreen` with a single action "Update company" → `/companies/edit/:id`.
3. Renders two columns with `ViewField`.

**Alternative flows / edge cases**
- Country name translation based on `i18n.language` (`country_name` or `country_name_spanish`).

### Roles with access
- `view` in `app.permissions["companies"]`.

### Sub-features / actions
- Edit company.

---

## Technical

### Components
- `src/components/Migrar/screens/Companies/CompaniesView.jsx` — screen.
- `src/components/Migrar/HeaderScreen/HeaderViewScreen.jsx`.
- `src/components/Migrar/componentes/ViewField.jsx`.

### State & contexts
- `useState`: `data`.
- Hooks: `useFetch`, `HandlerApp`.
- `useParams` (`id`).

### Endpoints consumed
| Verb | Path | When | Notes |
|-------|------|--------|-------|
| GET | `companies/:id` | On mount | — |

### External dependencies
- `react-i18next`.

### Implementation notes
- Read-only; it does not include delete (handled from the table).
- Cross-links: [[Companies]], [[Company Form]].
