---
title: Expenses Variable
tags: [barberlytics, frontend, expenses, feature]
updated: 2026-07-20
type: feature
---
# Expenses Variable

## Route

`/expenses/variable/create` — creation
`/expenses/variable/edit/:id` — editing
`/expenses/variable/view/:id` — detail

## Functional

### Description
Management of variable (one-off / non-recurring) expenses. Each expense has a name, value, description, and a gallery of receipts.

### Flows
**Create/Edit (`ExpensesVariableForm`)**
1. If there is an `:id`, `GET expenses/variable/:id` fills the form.
2. The user fills in name, value (`InputNumber`), description, gallery (`UploadGallery`).
3. Submit: `POST expenses/variable` or `PUT expenses/variable/:id`. Redirects to `/expenses` with `state.screen = 1` (Variable tab).
4. Cancel with modal.

**View (`ExpensesVariableView`)**
1. `GET expenses/variable/:id` on mount.
2. `HeaderViewScreen` with Edit and Delete (per permissions).
3. Delete opens a `CentralModal` → `DELETE expenses/variable/:id` → navigates to `/expenses`.

**Alternative flows / edge cases**
- Does not require prior params (unlike fixed, which loads frequencies).
- The post-save redirect keeps the user on the Variable tab.

### Roles with access
- `expenses` in `app.permissions` (view/create/update/delete).

### Sub-features / actions
- Create / edit / view / delete a variable expense.
- Upload receipts.

---

## Technical

### Components
- `src/components/pages/Expenses/ExpensesForm/ExpensesVariableForm.jsx` — create/edit form.
- `src/components/pages/Expenses/ExpensesView/ExpensesVariableView.jsx` — detail.
- `src/components/Migrar/HeaderScreen/HeaderEditScreen.jsx` / `HeaderViewScreen.jsx`.
- Inputs: `InputTextValidate`, `InputNumber`.
- `src/components/Migrar/componentes/files/UploadGallery.jsx`.
- `src/components/Migrar/componentes/InfoClient.jsx`.
- `src/components/atoms/CentralModal/CentralModal.jsx`.

### State & contexts
- `useState`: `formData` (expensevariable_name, expensevariable_value, expensevariable_description, expensevariable_gallery), `variableExpense`, `modalVisible`, `options`.
- `useContext(AppContext)` — `app.permissions`.
- `react-hook-form`.
- Hooks: `useFetch`, `HandlerApp`.

### Endpoints consumed
| Verb | Path | When | Notes |
|-------|------|--------|-------|
| GET | `expenses/variable/:id` | Edit / View | — |
| POST | `expenses/variable` | Create | — |
| PUT | `expenses/variable/:id` | Edit | — |
| DELETE | `expenses/variable/:id` | Delete | — |

### External dependencies
- `react-hook-form`, `react-i18next`, MUI (`Divider`).

### Implementation notes
- Cross-links: [[Expenses List]], [[Expenses Fixed]].
