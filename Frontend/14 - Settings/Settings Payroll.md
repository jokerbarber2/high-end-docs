---
title: Settings Payroll
tags: [barberlytics, frontend, settings, feature]
updated: 2026-07-20
type: feature
---
# Settings Payroll

## Route

`/settings/payroll`

## Functional

### Description
Configuration of the location's payroll pay cycle. It defines whether the payment is weekly, biweekly, or monthly and the start day of the cycle.

### Flows
1. Owner or Manager goes to `/settings/payroll`.
2. `GET settings/payroll/params` is requested, returning the `cycle` options (WEEKLY, BIWEEKLY, MONTHLY) and the `days` (for WEEKLY).
3. Then `GET settings/payroll` is requested with the current config and the form is prefilled.
4. Selecting `WEEKLY` → a day select appears (Monday-Sunday).
5. Selecting `BIWEEKLY` → a 1-15 select appears.
6. Selecting `MONTHLY` → a 1-30 select appears.
7. Save → `POST settings/payroll`.

**Alternative flows / edge cases**
- If `app.locationId === ''` it does not allow saving and shows the "selectLocation" alert.
- Changing the cycle resets `payroll_payment_start` to "".

### Roles with access
- **Owner** (profile 1) — yes.
- **Admin** (profile 2) — yes.
- **Manager** (profile 3) — if they have `app.permissions["settings/payroll"]?.includes("update")`.
- **Receptionist / Barbers** — no.

### Sub-features / actions
- Select cycle.
- Select start day (based on cycle).
- Save.

---

## Technical

### Components
- `src/components/Migrar/screens/Settings/SettingsPayrollFormScreen.jsx`.
- `src/components/Migrar/componentes/Inputs/InputSelect/InputSelect`.
- `HeaderViewScreen`.

### State & contexts
- `AppContext` — `app.locationId`.
- `useForm` (react-hook-form).
- Local state: `cycle`, `day`, `formData`.

### Endpoints consumed
| Verb | Path | When | Notes |
|-------|------|--------|-------|
| GET   | `settings/payroll/params` | On mount | Returns `cycle` and `days`. |
| GET   | `settings/payroll` | After params | Current config. |
| POST  | `settings/payroll` | On save | — |

### External dependencies
- MUI `Divider`.
- `react-i18next`.

### Implementation notes
- The `listBiweeklyDays` (1-15) and `listMonthlyDays` (1-30) arrays are local to the component; the backend does not send them.
- Cross-links: [[Settings Root]], related to the `Payroll` module (`/payroll`) of the `06 - POS & Payroll` area.
