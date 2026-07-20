---
title: Payment Declined
tags: [barberlytics, frontend, subscription-billing, feature]
updated: 2026-07-20
type: feature
---
# Payment Declined

## Route

`/payment-declined`

## Functional

### Description
Public payment-gateway callback when the transaction is declined. It receives the transaction parameters via query string, notifies the backend of the failure, and shows a summary with the option to return to the plans list or ask for help.

### Flows
1. The gateway redirects the user to `/payment-declined?responseCode=...&transactionReferenceId=...&...`.
2. If `responseCode` is present, `handleSubmitForm()` fires on mount.
3. A `POST /subscriptions/failed/payment` is made with the 11 body fields (`responseCode`, `transactionReferenceId`, `transactionNumber`, `batchNumber`, `cardType`, `cardLast4Digit`, `transactionId`, `responseApprovalCode`, `RRN`, `totalAmount`, `amount`).
4. The query params are cleared (`replace: true`).
5. The returned data is shown (`name`, `lastname`, `username`, `email`, `plan`, `price`).
6. "Back to home" button → `/plans-subscription` (to retry the purchase).
7. "Need help?" link → `/authenticate/contact`.

**Alternative flows / edge cases**
- The `Steps` component shows step 1 as an error (X icon) and step 2 active with "Declined".
- ES/EN language switch.
- If the request fails, the detail is not shown (`data.length === 0`).

### Roles with access
- Public (arriving from the gateway) — yes
- Existing users retrying a payment — yes

### Sub-features / actions
- Report the failed payment to the backend.
- Return to the plan selection.
- Contact support.
- Language switch.

### Endpoints consumed
| Verb | Route | When | Notes |
|-------|------|--------|-------|
| POST  | `{urlBackend}/subscriptions/failed/payment` | On mount (if `responseCode`) | Body with 11 transaction fields. Response: `data[0]` with `name`, `lastname`, `username`, `email`, `plan`, `price`. |

---

## Technical

### Components
- `src/components/pages/Subscriptions/PaymentDeclinedScreen.jsx` — complete screen.
- `src/components/Migrar/componentes/steps/Steps` — step indicator (with `errorStep={1}`).
- `ButtonOutline`.

### State & contexts
- `useState`: `data`, `loader`, `language`, `stepPosition`.
- `useSearchParams` to read and clear the query params.
- `useTranslation`.

### External dependencies
- `axios`, `react-i18next`, MUI.
- Payment-gateway integration (same as Approved).

### Implementation notes
- The POST body has 11 fields vs. the 13 of Approved (it does not send `responseCardToken` or `consumerId`). However, `handleResetParams` does clear those two — asymmetric.
- Cross-links: [[Plans]], [[Buy Subscription]], [[Payment Approved]], [[Contact]].
