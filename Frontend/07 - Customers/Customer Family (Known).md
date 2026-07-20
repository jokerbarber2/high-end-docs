---
title: Customer Family (Known)
tags: [barberlytics, frontend, customers, feature]
updated: 2026-07-20
type: feature
---
# Customer Family (Known)

## Route

`/customers/:idParent/create/known`

## Functional

### Description
Form to associate a family member/acquaintance (known) with an existing customer (parent). It allows reusing a customer that already exists in the business or creating a brand-new one, defining the relationship between the two (father, mother, son, wife, etc.).

### Flows
1. `idParent` is taken from the URL and stored in `customer_parent`.
2. On mount, `GET customers/knowns/params` is called to load the relationship types.
3. The user enters a phone number → on blur or when 12 digits are completed, `handleSearchUser` runs and calls `GET get_customers_by_company/:phone`:
   - If a customer exists: fills in first name, last name, email, stores `customer_id`, and disables those inputs.
   - If none exists: enables the inputs to create a new associated customer.
4. The user picks a relationship and confirms.
5. Submit fires `POST customers/knowns` and redirects to `/customers`.

**Alternative flows / edge cases**
- If the phone is too short (<12), no search is performed.
- Optional image (`BoldUploadImage`).
- Cancel triggers a modal via `HeaderEditScreen`.

### Roles with access
- Requires `app.permissions["customers/knowns"].includes("create")` — filtered in [[Customer View (Tabs)]] before showing the action.

### Sub-features / actions
- Customer search by phone to reuse an existing one.
- Selection of relationship type.
- Image upload.

---

## Technical

### Components
- `src/components/Migrar/screens/Customers/CustomerFamilyForm.jsx` — screen.
- `Inputs/InputPhone` with prop `onAction={handleSearchUser}`.
- `Inputs/InputSelect`, `InputTextValidate`, `InputEmail`, `BoldUploadImage`.
- `HeaderEditScreen`.

### State & contexts
- `react-hook-form` (`mode: 'onChange'`) — reactive validation.
- `useState`: `permissions`, `selectedValue`, `relationship`, `isDisabled`, `form`.
- `useContext(AppContext)` — `app.permissions[endpoint]`.
- `useFetch`, `HandlerApp`.

### Endpoints consumed
| Verb | Route | When | Notes |
|-------|------|--------|-------|
| GET | `customers/knowns/params` | On mount | List of relationship types. |
| GET | `get_customers_by_company/:phone` | Phone onAction | Searches for an existing customer by phone. |
| POST | `customers/knowns` | Submit | Creates the link / family customer. |

### External dependencies
- `@mui/material` (`Divider`).
- `react-hook-form`.

### Implementation notes
- The form keeps `customer_id: null` for a new customer; it is filled only if a match is found by phone.
- The name/last name/email inputs are disabled when an existing customer is detected, to prevent editing their data.
- Cross-links: [[Customer View (Tabs)]], [[Customers List]].
