---
title: Payment Approved
tags: [barberlytics, frontend, subscription-billing, feature]
updated: 2026-07-20
type: feature
---
# Payment Approved

## Route

`/payment-aproved`

## Functional

### Description
Public payment-gateway callback when the transaction is approved. It receives the transaction parameters via query string, reports them to the backend to confirm the invoice, and shows a basic receipt to the user.

### Flows
1. The gateway redirects the user to `/payment-aproved?responseCode=...&transactionReferenceId=...&...` (13 query params).
2. If `responseCode` is present, `handleSubmitForm()` fires on mount.
3. A `POST /subscriptions/approved/payment` is made with the body built from the query params (`responseCode`, `transactionReferenceId`, `transactionNumber`, `batchNumber`, `cardType`, `cardLast4Digit`, `transactionId`, `responseApprovalCode`, `RRN`, `totalAmount`, `amount`, `responseCardToken`, `consumerId`).
4. The query params are cleared from the URL (`setSearchParams(..., {replace: true})`).
5. On success, data is populated: first/last name/phone/email of the subscription, billing date, `transactionReferenceId`, plan, total.
6. "Continue" button → `/download-app`.

**Alternative flows / edge cases**
- If the user reloads the screen without query params, nothing fires — but no data is shown either (it is left empty).
- ES/EN language switch.
- The `Steps` component shows step 2 active (Payment Confirmed) and step 3 pending (Download App).

### Roles with access
- Public (arriving from the gateway) — yes
- Existing users upgrading a plan — yes

### Sub-features / actions
- Confirm the payment to the backend.
- Show the receipt (purchase and buyer data).
- Navigate to Download App.
- Language switch.

### Endpoints consumed
| Verb | Route | When | Notes |
|-------|------|--------|-------|
| POST  | `{urlBackend}/subscriptions/approved/payment` | On mount (if `responseCode`) | Body with 13 transaction fields. Response: `data[0]` with `transactions[0].tx_subscription`, `bill_payment_date`, `bill_concept`, `bill_total_paid`. |

---

## Technical

### Components
- `src/components/pages/Subscriptions/PaymentAprovedScreen.jsx` — complete screen.
- `src/components/Migrar/componentes/steps/Steps` — step indicator.
- `ButtonPrimary`.

### State & contexts
- `useState`: `loader`, `language`, `data`, `stepPosition`.
- `useSearchParams` to read and clear the query params.
- `useTranslation`.

### External dependencies
- `axios`, `react-i18next`, MUI.
- Payment-gateway integration (probably Bold): the query param names suggest that processor.

### Implementation notes
- The URL contains `aproved` (typo, missing the `p`). It is the official route used by the backend in the callback.
- `getFormatDate` strips `+00:00`/`+00` from the string before `new Date(...)` to avoid timezone shifts.
- `formatCurrency` fixes `USD` with `Intl.NumberFormat("en-US")` — it does not respect the company's currency.
- Cross-links: [[Buy Subscription]], [[Download App]], [[Payment Declined]].
