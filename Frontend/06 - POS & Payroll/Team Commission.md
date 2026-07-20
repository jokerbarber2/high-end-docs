---
title: Team Commission
tags: [barberlytics, frontend, pos-payroll, feature]
updated: 2026-07-20
type: feature
---
# Team Commission

## Route

`/team-commission` — configuration of commission rules for the team.

## Functional

### Description
Configuration screen for "what gets deducted" before calculating a barber's commission. It is a form with 4 checkboxes that determine whether discounts, taxes, service cost, and product cost are deducted when calculating the commission on sales.

### Flows
1. `sendRequest` → `GET commissions` → returns `data[0]` with the 4 `settingcommission_deduct_*` flags.
2. `filterData` populates the local `form` and calls react-hook-form's `setValue`.
3. The user checks/unchecks the checkboxes.
4. "save" button → `handleSubmitForm` → `POST commissions` with the 4 flags as 0/1 (converted from the form's booleans).

**Alternative flows / edge cases**
- A change of `app.locationId` or `app.profile` re-runs `sendRequest`.
- If `response.data` is empty, the form keeps its defaults (all set to 0).

### Roles with access
- There is no profile check in the component. It depends on access to the sidebar item (backend/`commissions` permission).

### Sub-features / actions
- Toggle "Deduct Discounts" — `settingcommission_deduct_discounts`.
- Toggle "Deduct Taxes" — `settingcommission_deduct_taxes`.
- Toggle "Deduct Service Cost" — `settingcommission_deduct_service_cost`.
- Toggle "Deduct Product Cost" — `settingcommission_deduct_product_cost`.
- Save.

---

## Technical

### Components
- `src/components/Migrar/screens/Settings/CommissionsScreen.jsx` (176 lines).
- `src/components/Migrar/HeaderScreen/HeaderViewScreen.jsx` — standard header.

### State & contexts
- `AppContext` — `locationId`, `profile`.
- Local state: `data`, `form` with the 4 flags.
- Hooks: `useForm` (react-hook-form), `useFetch`, `useTranslation`, `useNavigate` (imported but not used).

### Endpoints consumed
| Verb | Route | When | Notes |
|-------|------|--------|-------|
| GET | `commissions` | On mount / location/profile change | Returns `data[0]` with the 4 flags. |
| POST | `commissions` | On save | Body with the 4 flags as 0/1. |

### External dependencies
- `react-hook-form`.
- `@mui/material` (Checkbox, Divider).

### Implementation notes
- HTML bug: line 150 uses `<o>` (invalid element) instead of `<p>`. Copy-paste error.
- The react-hook-form `register(...)` calls are duplicated with manual `checked` + `onChange` that update the local `form` — `register` adds nothing and could be removed (the RHF value is no longer used).
- The `id` state is declared but never set (line 21: `const [id] = useState();`).
- There is no form validation (`errors` is imported but not used).
- Cross-links: [[Payroll]], [[Sales Tips]].
