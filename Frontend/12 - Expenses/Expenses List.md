---
title: Expenses List
tags: [barberlytics, frontend, expenses, feature]
updated: 2026-07-20
type: feature
---
# Expenses List

## Route

`/expenses/`

## Functional

### Description
Main screen of the expenses module with two tabs: **Fixed** (recurring) and **Variable** (one-off). Each tab loads its own list.

### Flows
1. On entry it loads the initial tab (Fixed by default, based on `location.state.screen`).
2. `HeaderScreen` with Create Fixed and Create Variable actions (per permissions).
3. Fixed tab (`FixedExpensesScreen`):
   - `GET expenses/fixed` → table with name, frequency, value, and actions.
   - Search by name/frequency/value.
   - Actions: view (`/expenses/fixed/view/:id`), update (`/expenses/fixed/edit/:id`), delete (modal + `DELETE expenses/fixed/:id`).
4. Variable tab (`VariableExpensesScreen`):
   - `GET expenses/variable` → table with name, value, and actions.
   - Analogous actions: view/edit/delete (`/expenses/variable/*`, `DELETE expenses/variable/:id`).

**Alternative flows / edge cases**
- Empty state with a CTA to create the first expense (if there is `create`).
- The forms open in dedicated routes (not modals).
- Changing location reloads both tabs.

### Roles with access
- `expenses` in `app.permissions` (view/create/update/delete).
- **Owner/Admin/Manager** — CRUD.
- **Barber** — normally no access.

### Sub-features / actions
- Fixed tab: listing + actions.
- Variable tab: listing + actions.
- Create fixed / Create variable.

---

## Technical

### Components
- `src/components/pages/Expenses/ExpensesList/ExpensesTabs.jsx` — container.
- `src/components/pages/Expenses/ExpensesList/FixedExpensesScreen.jsx` — Fixed tab.
- `src/components/pages/Expenses/ExpensesList/VariableExpensesScreen.jsx` — Variable tab.
- `src/components/atoms/Tabs/TabsNavigationsList.jsx`.
- `src/components/Migrar/HeaderScreen/HeaderScreen.jsx`.
- `src/components/atoms/CentralModal/CentralModal.jsx` — delete confirmation.
- `react-data-table-component`.

### State & contexts
- `useState`: `actions`, `data`, `filterText`, `permissions`, `filteredData`, `modalVisible`, `idExpense`, `showResult`.
- `useContext(AppContext)` — `app.permissions`, `app.profile`, `app.locationId`.
- Hooks: `useFetch`, `HandlerApp`.

### Endpoints consumed
| Verb | Path | When | Notes |
|-------|------|--------|-------|
| GET | `expenses/fixed` | Fixed tab on mount | — |
| DELETE | `expenses/fixed/:id` | Delete fixed | — |
| GET | `expenses/variable` | Variable tab on mount | — |
| DELETE | `expenses/variable/:id` | Delete variable | — |

### External dependencies
- `react-data-table-component`, `react-i18next`.

### Implementation notes
- Both lists use the same permissions key (`expenses`); comments in the code show that a split was planned (`expenses/fixed` / `expenses/variables`) but not carried out.
- Styling with inline customStyles in the table (padding, min-height) — consistent between the two tabs.
- Cross-links: [[Expenses Fixed]], [[Expenses Variable]].
