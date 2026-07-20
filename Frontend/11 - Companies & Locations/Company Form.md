---
title: Company Form
tags: [barberlytics, frontend, companies-locations, feature]
updated: 2026-07-20
type: feature
---
# Company Form

## Route

`/companies/create` — creation
`/companies/edit/:id` — editing

## Functional

### Description
Simple form to create or edit a company. Fields: legal name, short name, tax identification, website, phone with extension, number of barbers.

### Flows
1. If there is an `:id`, `GET companies/:id` prefills the form.
2. The user fills out the form (validations via `react-hook-form`).
3. Submit: `POST companies` (create) or `PUT companies/:id` (edit).
4. On save it redirects to `/companies`.

**Alternative flows / edge cases**
- The phone field uses `InputPhone` (international formatting).
- No image/logo handling in this form.

### Roles with access
- `create`/`update` in `app.permissions["companies"]`.

### Sub-features / actions
- Cancel (confirmation modal via `HeaderEditScreen`).
- Save (create/update).

---

## Technical

### Components
- `src/components/Migrar/screens/Companies/CompaniesForm.jsx` — single form.
- `src/components/Migrar/HeaderScreen/HeaderEditScreen.jsx`.
- Inputs: `InputTextValidate`, `InputPhone`.

### State & contexts
- `useState`: `formData` (company_name, company_short_name, company_identification, company_website, company_phone, company_ext, company_barbers).
- `react-hook-form` (`register`, `handleSubmit`, `errors`, `setValue`, `control`).
- Hooks: `useFetch`, `HandlerApp`.

### Endpoints consumed
| Verb | Path | When | Notes |
|-------|------|--------|-------|
| GET | `companies/:id` | On mount edit | — |
| POST | `companies` | Create | — |
| PUT | `companies/:id` | Edit | — |

### External dependencies
- `react-hook-form`, `react-i18next`.

### Implementation notes
- Cross-links: [[Companies]], [[Company View]].
