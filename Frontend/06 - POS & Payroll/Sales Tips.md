---
title: Sales Tips
tags: [barberlytics, frontend, pos-payroll, feature]
updated: 2026-07-20
type: feature
---
# Sales Tips

## Route

`/sales-tips` — point-of-sale tip configuration.

## Functional

### Description
Configuration screen for suggested tips shown when closing a checkout. It allows defining multiple values in `percent` (percentage) or `amount` (fixed amount) mode, selecting which one is the default, and saving it.

### Flows
1. On mount, `getParams` → `GET settings/tips/params` (to obtain the `tips` catalog) and then `sendRequest` → `GET settings/tips` to fetch the already-configured tips.
2. The tips are grouped locally into `internData.percent[]` and `internData.amount[]`.
3. The percent/amount toggle switches between the two visible lists.
4. `AddMultipleTips` allows adding/editing/deleting tips.
5. "save" button → `handleSubmitForm` → `POST settings/tips` with the combined array (not filtered by type; the backend receives percent and amount together).
6. "tips default" selector + floppy button → `handleUpdateForm` → `PUT settings/tips/default/:id` to mark the default tip.

**Alternative flows / edge cases**
- A change of `app.profile` resets data, tips, and `internData` to empty and calls `getParams` again.
- The percent/amount toggle runs `handleFormTwo`, which resets `tip_value` to "".
- Tips without a `tip_value` (undefined or empty) are filtered out before the POST.

### Roles with access
- Depends on the `settings/tips` permission in `app.permissions`. The component only consumes it for rendering (`setPermissions` line 44), but it does not restrict actions — any user who reaches the route can edit.

### Sub-features / actions
- Add tip (percent or amount).
- Edit the value of an existing tip.
- Delete tip.
- Mark a tip as default.
- Save changes.

---

## Technical

### Components
- `src/components/Migrar/screens/Tips/TipsScreen.jsx` (300 lines).
- `src/components/Migrar/componentes/addMultipleTips/AddMultipleTips.jsx` — form array for tips.
- `src/components/Migrar/componentes/Inputs/InputSelect/InputSelect.jsx` — select for the default tip.
- `src/components/atoms/Cards/BusinessDetails/CardBlueMessages.jsx` — informational note.
- `src/components/Migrar/HeaderScreen/HeaderViewScreen.jsx` — header.

### State & contexts
- `AppContext` — `permissions`, `profile`.
- Local state: `data`, `tips` (catalog), `option` (percent|amount), `permissions`, `typeOption`, `selectedTipId`, `internData: {percent: [], amount: []}`, `form`.
- Hooks: `useForm` (react-hook-form), `useFetch`, `useTranslation`, `useNavigate`.

### Endpoints consumed
| Verb | Route | When | Notes |
|-------|------|--------|-------|
| GET | `settings/tips/params` | On mount / profile change | Returns the `tips` catalog for the `InputSelect`. |
| GET | `settings/tips` | After `params` | Returns configured tips. |
| POST | `settings/tips` | On save | Body: array `[{tip_type, tip_value, tip_id?}]`. |
| PUT | `settings/tips/default/:id` | On marking default | Body: id. |

### External dependencies
- `react-hook-form`.
- `@mui/material` (Divider).

### Implementation notes
- There are two `useEffect`s that set the same `internData` — one reads from `data` (backend) and the other rehydrates the form with `setValue`. Slightly confusing.
- `nav` is imported but not used.
- Cross-links: [[Checkout Appointment]], [[Team Commission]].
