---
title: Billing Details
tags: [barberlytics, frontend, settings, feature]
updated: 2026-07-20
type: feature
---
# Billing Details

## Route

`/settings/billing-details`

## Functional

### Description
Screen for configuring the billing address, the default payment method, and viewing the history of invoices issued for the Barberlytics subscription. It also allows downloading each invoice as a PDF.

### Flows
1. Owner goes to `/settings/billing-details`.
2. `GET settings/billing-details` returns the address, current plan, default payment method, and array of transactions.
3. Two top cards are shown:
   - "Billing address" — business data (name, address, city, state, zipcode). The "Edit details" button opens `RightModal2` with `BodyBillingModal`.
   - "Default payment" — shows the first card (`CardPaymentMethod`) with an "Edit" button that navigates to `/settings/manage-payment`.
4. Below, a paginated listing (`DataTable` from `react-data-table-component`) with the invoices:
   - Columns: type, total (divided by 100), date, action (download PDF).
5. Download: `GET /settings/billing-details/download/:bill_reference` with `responseType: 'blob'` and manual auth headers. An in-memory `<a download>` is generated.

**Alternative flows / edge cases**
- If no address is defined, it shows `billing.addressNotDefined`.
- The type/month/year filters are rendered but do not apply real filtering to the `DataTable` (they only set `filterText`, which is not connected).

### Roles with access
- **Owner** (profile 1) — yes.
- **Admin** (profile 2) — yes.
- **Manager** (profile 3) — yes if the link is visible (per `SettingsScreen`).
- **Receptionist / Barbers** — no.

### Sub-features / actions
- Edit the billing address (side modal).
- Navigate to Manage Payment Method.
- Download an invoice PDF per row.

---

## Technical

### Components
- `src/components/Migrar/screens/Settings/BillingDetailsAndInvoicesScreen.jsx` — screen.
- `src/components/atoms/RightModal/BodyBillingModal.jsx` — address form (uses `HandlerCountriesStatesCities` for country/state/city).
- `src/components/atoms/Cards/CardMethodPay/CardPaymentMethod.jsx`.
- `src/components/atoms/RightModal/RightModal2.jsx`.
- `react-data-table-component` for the table.

### State & contexts
- `AppContext` — `app.token`, `app.profile`, `app.company`, `app.locationId` for the download headers.
- Local state: `data`, `isModalVisible`, `filters`, `filterText`, `resetPaginationToggle`.

### Endpoints consumed
| Verb | Path | When | Notes |
|-------|------|--------|-------|
| GET   | `settings/billing-details` | On mount | Returns address, plan, cards, transactions. |
| GET   | `/settings/billing-details/download/:reference` | On clicking "Download" | Direct `axios` (not `useFetch`) with `responseType: 'blob'`. |

### External dependencies
- `axios` (direct) — for binary download.
- `react-data-table-component`.
- `moment-timezone` with locale from i18n.
- `HandlerCountriesStatesCities` (endpoint `general/get-states`, `general/get-cities`).

### Implementation notes
- `bill_total / 100` — the backend stores in cents.
- The auth headers are sent manually because direct `axios` does not go through `useFetch`.
- The filters do not work (technical debt).
- Cross-links: [[Manage Payment Method]], [[Settings Root]], [[My Profile]].
