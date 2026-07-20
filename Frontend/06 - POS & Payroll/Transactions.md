---
title: Transactions
tags: [barberlytics, frontend, pos-payroll, feature]
updated: 2026-07-20
type: feature
---
# Transactions

## Route

- `/transactions` — listing.
- `/transactions/view/:id` — read-only detail.

## Functional

### Description
Generic module for listing and viewing transactions (payments captured by the POS). It is a technical/administrative screen, not exposed as a business report (for reports, see [[Business Tab]] / [[Payroll]]).

### Flows
#### Listing (`/transactions`)
1. `sendRequest` → `GET transactions` → table with `tx_id`, `tx_code`, `tx_amount`.
2. Text filter by `tx_id | tx_code | tx_amount`.
3. Per-row actions: `view`, `update`, `inactive`/`active` (based on `permissions`).
4. Buttons: `create` (not navigable, route not defined), `refresh`.

#### Detail (`/transactions/view/:id`)
1. `GET transactions/:id` → shows `tx_id`, `tx_code`, and a footer with `createdBy`, `createdAt`, `modifiedBy`, `modifiedAt`.

**Alternative flows / edge cases**
- The "create" button navigates to `/transactions/create` — but that route is NOT declared in `Router.jsx`. Dead or pending feature.
- The `delete` button is in the switch but has no implementation (empty case).
- `optionRequest` attempts `PUT transactions/:id` with `action: 'updateStatus', status: 0|1` for inactive/active — requires backend support.

### Roles with access
- Depends on the `transactions` permission in `app.permissions`. Actions are filtered by `permissions.indexOf(action)`.

### Sub-features / actions
- Filter by text.
- View detail.
- Update / delete / inactive / active (via `handlerApp.actions()` with the `tx` prefix).
- Selectable rows (checkbox column) — no bulk handler.
- Pagination.

---

## Technical

### Components
- `src/components/pages/Transactions/Transactions.jsx` (173 lines) — listing.
- `src/components/pages/Transactions/TransactionsView.jsx` (78 lines) — detail.

### State & contexts
- `AppContext` — `permissions`.
- Local state (`Transactions`): `data`, `filterText`, `resetPaginationToggle`, `permissions`.
- Local state (`TransactionsView`): `data`, `title`.

### Endpoints consumed
| Verb | Route | When | Notes |
|-------|------|--------|-------|
| GET | `transactions` | On mount + refresh | Full list. |
| GET | `transactions/:id` | On mount of TransactionsView | Detail. |
| PUT | `transactions/:id` | On `active`/`inactive` | Body `{action: 'updateStatus', status: 0|1}`. |

### External dependencies
- `react-data-table-component`.
- `react-i18next`, `react-router-dom`.

### Implementation notes
- The `/transactions/create` route referenced by the `create` handler does NOT exist → a button that leads nowhere.
- `TransactionsView` shows only ID and Code — very poor information for a detail view. Technical debt: enrich it with amount, type, customer, related bill, etc.
- `console.log(error)` in `Transactions.jsx:41` — debug code left in production.
- No translation for the "Transaction:" title in `TransactionsView.jsx:25` (hardcoded in English).
- Cross-links: [[Checkout Appointment]], [[Payroll]].
