---
title: Manage Payment Method
tags: [barberlytics, frontend, settings, feature]
updated: 2026-07-20
type: feature
---
# Manage Payment Method

## Route

`/settings/manage-payment`

## Functional

### Description
Management of the saved cards used to pay the Barberlytics subscription. It allows adding a new card (redirects to the external Bold gateway), marking one as default, and deleting. It also processes the gateway return when the user comes back with query parameters.

### Flows
1. Owner goes to `/settings/manage-payment`.
2. If the URL has `?responseCode=200` (gateway return after adding a card), `handleRegisterCardToken()` runs, doing `POST payment-methods/register/token/card` with all the transaction parameters (`transactionReferenceId`, `transactionNumber`, `cardLast4Digit`, `responseCardToken`, etc.).
3. If the `responseCode` is other than 200, it shows the error `subscriptionComponent.declinedStep`.
4. If there is no `responseCode`, it does `GET payment-methods` to list cards.
5. Each card is shown in `CardPaymentMethod` with "Set default", "Delete" buttons and the default badge.
6. The "Add payment method" button opens `RightModal2` with `BodyBillingPayModal`, which redirects to the external gateway.

**Alternative flows / edge cases**
- No cards: shows `billing.noPaymentMethods`.
- On setting default: `PUT /payment-methods/payment-default/:cardId`.
- On deleting: `DELETE payment-methods/:id`.
- `handleResetParams` clears all gateway query params after processing them.

### Roles with access
- **Owner** (profile 1) — yes.
- **Admin / Manager** — per permissions.
- **Barbers** — no.

### Sub-features / actions
- Add card (redirects to the external Bold gateway).
- Set default.
- Delete card.

---

## Technical

### Components
- `src/components/Migrar/screens/Settings/ManagePaymentMothodScreen.jsx` (typo in the name "Mothod").
- `src/components/atoms/RightModal/BodyBillingPayModal.jsx` — form that triggers the redirect to the gateway.
- `src/components/atoms/Cards/CardMethodPay/CardPaymentMethod.jsx`.

### State & contexts
- `useSearchParams` from `react-router-dom` to read the gateway return query params.
- Local state: `data`, `isModalVisible`.

### Endpoints consumed
| Verb | Path | When | Notes |
|-------|------|--------|-------|
| GET   | `payment-methods` | On mount (no responseCode) | — |
| POST  | `payment-methods/register/token/card` | On returning from the gateway with `responseCode=200` | Sends all the transaction params. |
| PUT   | `/payment-methods/payment-default/:cardId` | On marking default | — |
| DELETE| `payment-methods/:id` | On deleting | — |

### External dependencies
- **Bold** — external gateway (apparently Colombian). See [[Payment Gateways]].
- `react-router-dom` `useSearchParams`.

### Implementation notes
- The listing uses `data[0]` as the default card in `Billing Details`, but here each card has a `paymentmethod_default` that decides the badge.
- Cross-links: [[Billing Details]], [[Payment Gateways]], [[Payment Integration]].
