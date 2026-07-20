---
title: Expenses Fixed
tags: [barberlytics, frontend, expenses, feature]
updated: 2026-07-20
type: feature
---
# Expenses Fixed

## Route

`/expenses/fixed/create` — creation
`/expenses/fixed/edit/:id` — editing
`/expenses/fixed/view/:id` — detail

## Functional

### Description
Management of fixed (recurring) expenses. Each expense has a name, value, frequency (monthly, biweekly, etc.), description, and a gallery of receipts.

### Flows
**Create/Edit (`ExpensesFixedForm`)**
1. On mount it loads `GET expenses/fixed/params` with `expensefixed_frequencies` for the frequency selector.
2. If there is an `:id`, `GET expenses/fixed/:id` fills the form.
3. The user fills in name, value (`InputNumber`), frequency (`InputSelect`), description, and gallery (`UploadGallery`).
4. Submit: `POST expenses/fixed` or `PUT expenses/fixed/:id`. Redirects to `/expenses`.
5. Cancel: modal via `HeaderEditScreen`.

**View (`ExpensesFixedView`)**
1. `GET expenses/fixed/:id` on mount.
2. `HeaderViewScreen` with Edit and Delete actions.
3. Shows information with `InfoClient` (name, value, frequency, description, gallery).
4. Delete opens a `CentralModal` → `DELETE expenses/fixed/:id` → navigates to `/expenses`.

**Alternative flows / edge cases**
- No gallery does not break the render.
- Changing location does not reload the point view (it is already loaded by id).

### Roles with access
- `expenses` in `app.permissions` (view/create/update/delete).

### Sub-features / actions
- Create / edit / view / delete a fixed expense.
- Upload receipts.

---

## Technical

### Components
- `src/components/pages/Expenses/ExpensesForm/ExpensesFixedForm.jsx` — create/edit form.
- `src/components/pages/Expenses/ExpensesView/ExpensesFixedView.jsx` — detail.
- `src/components/Migrar/HeaderScreen/HeaderEditScreen.jsx` / `HeaderViewScreen.jsx`.
- Inputs: `InputTextValidate`, `InputNumber`, `InputSelect`.
- `src/components/Migrar/componentes/files/UploadGallery.jsx`.
- `src/components/Migrar/componentes/InfoClient.jsx`.
- `src/components/atoms/CentralModal/CentralModal.jsx`.

### State & contexts
- `useState`: `frequency`, `formData` (expensefixed_name, expensefixed_value, expensefixed_frequency, expensefixed_description, expensefixed_gallery), `fixedExpense`, `modalVisible`, `options`.
- `useContext(AppContext)` — `app.permissions`.
- `react-hook-form`.
- Hooks: `useFetch`, `HandlerApp`.

### Endpoints consumed
| Verb | Path | When | Notes |
|-------|------|--------|-------|
| GET | `expenses/fixed/params` | On mount form | Brings `expensefixed_frequencies`. |
| GET | `expenses/fixed/:id` | Edit / View | — |
| POST | `expenses/fixed` | Create | — |
| PUT | `expenses/fixed/:id` | Edit | — |
| DELETE | `expenses/fixed/:id` | Delete | — |

### External dependencies
- `react-hook-form`, `react-i18next`, MUI (`Divider`).

### Implementation notes
- Frequencies come from the backend; they are not hardcoded.
- Cross-links: [[Expenses List]], [[Expenses Variable]].
