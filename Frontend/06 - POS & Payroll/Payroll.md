---
title: Payroll
tags: [barberlytics, frontend, pos-payroll, feature]
updated: 2026-07-20
type: feature
---
# Payroll

## Route

`/payroll` — payroll and team payment report.

## Functional

### Description
Team payroll report split into 3 tabs according to the barber's payment model: Commission (commission on sales), Rent (chair/rental), Salary (fixed salary). Each tab lists the barbers with their totals per period (weekly / biweekly / monthly / custom) and allows downloading as CSV, Excel, or PDF.

### Flows
1. On mounting `PayrollTabs`, 3 tabs are built with `PayrollCommissionScreen`, `PayrollRentScreen`, `PayrollSalaryScreen`.
2. Each screen runs:
   - `sendRequest` → `GET payroll?type={COMMISSION|RENT|SALARY}` (no dates; the backend returns the default period).
   - Sets `periodRange` (`WEEKLY | BIWEEKLY | MONTHLY | CUSTOM`) and `startDayOfPeriod` from the response.
   - `getRangeDate` computes the date range based on `periodRange` and `startDayOfPeriod`.
3. The user can filter by location and by a custom date range.
4. When filters change → `sendRequestWithFilters` with explicit `startDate`/`endDate`.
5. Download → `downloadReport(mode)` → `GET payroll/export?mode=...` with manual headers (Authorization, Profile, Company, Location, Timezone).

**Alternative flows / edge cases**
- See `TODO.md` in the folder: the screen needs API adjustments for the download options (ticket BAR-908, 2025-08-04, Vicente Bolivar).
- `PayrollSalaryScreen` — checks with `null && undefined` in a conditional (lines 76-79), which is probably not what was intended.
- The `HeaderScreen` of `PayrollTabs` receives `actions={exportActions}` — set from each sub-screen via `setExportActions` so that the top bar has the download buttons contextualized to the active tab.

### Roles with access
- There are no explicit profile checks in the components. It depends on access to the sidebar item (the backend controls it via permissions).

### Sub-features / actions
- Switch tab (Commission / Rent / Salary).
- Filter by location.
- Change the date range.
- Download CSV / Excel / PDF.
- Select rows to (possibly) download only those — there is a `selectedRows` state but its use is not visible in the truncated code.

---

## Technical

### Components
- `src/components/pages/Payroll/PayrollTabs.jsx` (48 lines) — orchestrator. Sets `actions` with the 3 tabs.
- `src/components/pages/Payroll/PayrollCommissionScreen.jsx` (515 lines).
- `src/components/pages/Payroll/PayrollRentScreen.jsx` (510 lines).
- `src/components/pages/Payroll/PayrollSalaryScreen.jsx` (490 lines).
- `src/components/pages/Payroll/DateRangePicker.jsx` (55 lines) — specific date range picker.
- `src/components/Migrar/componentes/Inputs/InputRangeDate/InputRangeDate.jsx` — shared input.
- `src/components/Migrar/componentes/Inputs/InputSelect/InputSelectNoValidated.jsx` — location select.

### Table columns (Commission)
- Member (`fullname` + `user_photo`).
- Services (`services_sold`).
- Services Sales, Products Sales.
- Services Commissions, Products Commissions.
- Total Commission (computed in the frontend: `service_commission + product_commission`).
- Taxes, Tips, Net Pay (`payment`).

### State & contexts
- `AppContext` — `timezone`, `locations`, `profile`.
- Local state: `data`, `filteredData`, `startDate`, `endDate`, `changedDates`, `locations`, `selectLocationId`, `resetPaginationToggle`, `initCharge`, `periodRange`, `startDayOfPeriod`, `rangeDates`, `selectedRows`, `resetInputDates`, `dayOfPeriod`, `customDates`.

### Endpoints consumed
| Verb | Route | When | Notes |
|-------|------|--------|-------|
| GET | `payroll?locationId=&startDate=null&endDate=null&type=COMMISSION|RENT|SALARY` | On mount per tab | Returns `data[]`, `range`, `startDate`, and `days_for_range` on each row. |
| GET | `payroll?locationId=&startDate=&endDate=&type=...` | On filter change | Fetch with dates. |
| GET | `${env.urlBackend}/payroll/export?mode=csv|excel|pdf&locationId=&startDate=&endDate=` | Download | Uses native `fetch` (not `useFecth`) with Auth, Profile, Company, Location, Timezone headers read from `localStorage`. |

### External dependencies
- `moment-timezone`.
- `react-data-table-component`.
- `react-i18next`.
- `env-local` (for `env.urlBackend`).

### Implementation notes
- The 3 sub-screens are nearly identical: same layout, same state, same date logic — only the `type` and the columns differ. Clear technical debt: extract a `usePayroll(type)` hook and a base component.
- Download authentication: the headers are read manually from `localStorage` instead of using the interceptor of the `useFecth` hook — any change to the auth mechanism requires touching 3 places.
- `TODO.md` (Vicente Bolivar, 2025-08-04, BAR-908): validate 100% of the PDF/CSV/Excel download functionality once the backend is fixed.
- Cross-links: [[Team Commission]], [[Transactions]].
