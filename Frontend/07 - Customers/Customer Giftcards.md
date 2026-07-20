---
title: Customer Giftcards
tags: [barberlytics, frontend, customers, feature]
updated: 2026-07-20
type: feature
---
# Customer Giftcards

## Route

`/customers/view/:id/giftcards`

## Functional

### Description
Lists the giftcards associated with a customer, split into two tabs: **Bought** (bought by the customer) and **Given** (received as a gift). Each card shows a masked code, a formatted value, and a status (Charged / Pending) based on `giftcard_consumed`.

### Flows
1. On mount, `GET customers/:id/giftcards` is called.
2. The data is filtered locally by `giftcard_type`: `bought` vs `receiver`.
3. `TabFilters` is shown with the two options.
4. Each "bought" giftcard is clickable and navigates to `/giftcards/view/:id` (see [[Giftcard View]]).
5. If there is no data, `EmptyState`.

**Alternative flows / edge cases**
- The dropdown actions (edit, message, call, create giftcard, appointment, sale, add family, delete) are defined but with placeholder endpoints — there are TODOs to wire them up.

### Roles with access
Shown when accessed from the customer view. The specific permissions depend on `app.permissions` (not currently filtered in this component).

### Sub-features / actions
- Switch Bought / Given tab.
- Navigate to the giftcard detail (bought only).
- Dropdown actions: most are placeholders.

---

## Technical

### Components
- `src/components/pages/Customers/CustomersGiftCards.jsx` — screen.
- `src/components/pages/Customers/Navbar.jsx` — secondary customer navigation.
- `atoms/Tabs/TabFilters` — Bought/Given chips.
- `atoms/Cards/Customer/Giftcard/CardWithButtonRight` — card with an action on the right.
- `Migrar/componentes/emptyState/EmptyState` + `ListEmptyState.giftcards`.
- `Migrar/HeaderScreen/HeaderViewScreen`.

### State & contexts
- `useState`: `permissions`, `menus`, `data`, `dataBought`, `dataGiven`, `type`, `showResult`.
- `useContext(AppContext)`.
- `useFetch`, `HandlerApp` (`cardNumberMask`, `formatCurrency`, `getStatusClass`).

### Endpoints consumed
| Verb | Route | When | Notes |
|-------|------|--------|-------|
| GET | `customers/:id/giftcards` | On mount | Returns all of the customer's giftcards. |

### External dependencies
- `react-router-dom` (`useParams`, `useNavigate`).

### Implementation notes
- Filtered by `giftcard_type === 'receiver'` (given) vs `giftcard_type === 'bought'`.
- The dropdown actions are hardcoded with placeholder endpoints — some are commented out.
- Cross-links: [[Customer View (Tabs)]], [[Giftcard View]].
