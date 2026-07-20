---
title: Customer Reputation
tags: [barberlytics, frontend, customers, feature]
updated: 2026-07-20
type: feature
---
# Customer Reputation

## Route

- `/customer/reputation` — listing.
- `/customer/reputation/view/:id` — view.
- `/customer/reputation/create` — creation.
- `/customer/reputation/edit/:id` — editing.

## Functional

### Description
CRUD of customer reputation (rating). Each record associates a customer with a `customerreputation_rating`. It serves as a reinforcement of the customer's behavior in the barbershop (independent of the "attitude" system reported from the customer detail).

### Flows
1. **Listing**: `GET customer/reputation` → table with id, customer name, and rating. Filter by customer and text search.
2. **Create/edit** (`CustomerReputationForms`): standard `POST/PUT customer/reputation` flow.
3. **View** (`CustomerReputationView`): read-only.
4. Standard actions: view / update / delete / active / inactive / refresh.

**Alternative flows / edge cases**
- The component shares the same generic structure as [[Customer Notes]].

### Roles with access
- Requires `app.permissions["customer/reputation"]` with `view`/`create`/`update`/`delete`.

### Sub-features / actions
- Filter by customer.
- Search.
- Standard CRUD.

---

## Technical

### Components
- `src/components/pages/CustomerReputation/CustomerReputation.jsx` — listing.
- `src/components/pages/CustomerReputation/CustomerReputationForms.jsx` — form.
- `src/components/pages/CustomerReputation/CustomerReputationView.jsx` — view.
- `react-data-table-component`.
- `utils/BoldSelect`.

### State & contexts
- `useState`: `data`, `permissions`, `menus`, `filters` (customer list), `filterText`, `resetPaginationToggle`.
- `useContext(AppContext)`.
- `useFetch`, `HandlerApp`.

### Endpoints consumed
| Verb | Route | When | Notes |
|-------|------|--------|-------|
| GET | `customer/reputation` | On mount, list | Full list. |
| GET | `customer/reputation/:id` | On mount, edit/view | Detail. |
| POST | `customer/reputation` | Create submit | Create. |
| PUT | `customer/reputation/:id` | Edit submit / active / inactive | Updates. |
| DELETE | `customer/reputation/:id` | Delete | Deletes. |

### External dependencies
- `react-data-table-component`.

### Implementation notes
- Almost identical structure to [[Customer Notes]] (same `handlerAction`, `optionRequest`, `deleteRow` pattern).
- The text "En esta sección podrás tener todo el control de tus productos." is also hardcoded — the same minor bug.
- Cross-links: [[Customer Notes]], [[Customer View (Tabs)]].
