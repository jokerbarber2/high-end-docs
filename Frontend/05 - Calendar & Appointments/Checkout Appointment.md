---
title: Checkout Appointment
tags: [barberlytics, frontend, calendar-appointments, feature]
updated: 2026-07-20
type: feature
---
# Checkout Appointment

## Route

`/checkout-appointment` — payment screen for an appointment (bill).

## Functional

### Description
POS screen. It is reached from the [[Calendar]] (the header's "checkout" menu or from an appointment detail), from a quick sale, or from a walk-in. It shows the bill items (services, products, combined walk-ins), allows editing quantities and prices, adding more services/products, splitting the bill, combining bills, and collecting payment via CASH / STRIPE (payment link) / MIXED / GIFT_CARD.

### Flows
1. Arrives with `location.state.data` (array of bills) or `location.state.quickSale` (id).
2. `id` is set to the `bill_id`.
3. `getPaymentMethods` → `GET /settings/pos-payment-methods` — filters out `CARD` and removes `MIXED` if there is no `GIFT_CARD`/`STRIPE`.
4. `sendRequest` → `GET bills/:id` — fetches the full bill detail (`bills_details`, `bill_subtotal`, `bill_total`, etc.).
5. The user sees the summary on the right, the payment methods on the left.
6. Can modify quantities (`increaseAndDecreaseQuantity`), prices (`updatePriceInBackend` → `PUT pos/update/pricing/:id`), delete items (`deleteMethod`), add products/services/walk-ins, combine bills (`BodyAppointmentCombine`), or split (`BodySplitPayment`).
7. On selecting a payment method (`updateBill(type)`):
   - CASH → `CashPaymentModal`.
   - STRIPE → `handlePaymentLink` → `POST bills/payment/link/:id` → shows a link to share.
   - MIXED → `BodyPaymentMixedModal` (multiple methods combined).
   - Other → `BodyCheckoutTipsModal` to add tips and confirm.
8. On confirming payment → `BodyPaymentConfirmedModal` or `BodyPaymentPendingModal` depending on the response.
9. Redirect to `SendReceiptModal` to send the receipt via email/SMS.

**Alternative flows / edge cases**
- If `bill_status === 'PAID'`, many handlers change: editing items is not allowed, only viewing or sending the receipt.
- If there is no associated booking (`bills_details.some(item => item.booking_id !== null)` is false), the payment link logic computes the credit card fee on the frontend from `settingfeecreditcard_type`/`rate`.
- `deleteMethod('bills/:id')` — deletes the whole bill if it removes the only item.

### Roles with access
- Any profile with the `pos.view` permission (inherited from the menu). Internal buttons limited by:
  - `pos.create` — add products.
  - `pos.update` — edit quantity, combine, split.
  - `pos.delete` — delete items.
  - `pos.price` — edit price.
  - `booking.create` — add services or walkins.
  - `booking.update` — combine bookings.

### Sub-features / actions
- Add products (`BodyCheckoutQuickSaleModal`).
- Add services (`ModalCreateAppointment` in `addService` mode).
- Combine appointments (`BodyAppointmentCombine`).
- Add walk-in (`BodyAddWalkingModal`).
- Split the bill (`BodySplitPayment`).
- Edit item (`BodyCheckoutEditAppointmentModal`).
- Edit price inline (es-CO format with dots as thousands and comma as decimal).
- Change quantity (recomputes subtotal/taxes on the frontend).
- Collect payment with multiple methods.
- Send receipt.

---

## Technical

### Components
- `src/components/Migrar/screens/Pos/CheckoutAppointment/CheckoutAppointment.jsx` (1220 lines).
- Associated modals (inside `src/components/Migrar/screens/Pos/`):
  - `CashPaymentModal/`
  - `CheckoutTips/BodyCheckoutTipsModal`
  - `BodyPaymentConfirmed/BodyPaymentConfirmedModal`
  - `BodyPaymentPending/BodyPaymentPendingModal`
  - `BodySplitPayment/BodySplitPayment`
  - `BodyAppointmentCombine/BodyAppointmentCombine`
  - `BodyAddWalking/BodyAddWalkingModal`
  - `SendReceiptModal/`
- `src/components/atoms/RightModal/BodyPaymentMixedModal.jsx`.
- `src/components/atoms/RightModal/BodyPaymentLinkModal.jsx`.
- `src/components/atoms/RightModal/CheckoutAppointment/BodyCheckoutQuickSaleModal.jsx`.
- `src/components/atoms/RightModal/CheckoutAppointment/BodyCheckoutEditAppointmentModal.jsx`.
- `src/components/Migrar/screens/Calendar/CreateAppointment/ModalCreateAppointment.jsx` — add-service modal.
- Cards: `CardWithIncrease`, `CardDetailsWithIcon`.

### State & contexts
- `AppContext` — `permissions`, `locationId`, `timezone`, `formatHour`.
- Local state (~30 useState): `data`, `id`, `customerId`, `tips`, `tipsType`, `paymentMethods`, `paymentResponse`, `paymentMethod`, `billDetailPaid` (object with `tipOption`, `tipValue`, `tipTotal`, `totalPaid`, `feeOption`, `feeValue`, `feeTotal`, `billTotal`, `billTotalCalculate`, `cashTotal`, `paymentMethod`), and a dozen modal flags.

### Endpoints consumed
| Verb | Route | When | Notes |
|-------|------|--------|-------|
| GET | `bills/:id` | On mount + after each mutation | Bill detail. |
| GET | `/settings/pos-payment-methods` | On mount | Available methods. |
| POST | `bills/payment/link/:id` | On paying with STRIPE | Generates a Stripe link. |
| DELETE | `bills/:billdetail_id` | On deleting an item | Note: uses `endpoint + '/' + billDetailId` with `endpoint = 'bills'`. |
| DELETE | `bills/:id` | On deleting the whole bill (`deleteMethod`). |
| PUT | `pos/:id` | On starting payment (`updateBill`) | Syncs quantities. |
| PUT | `pos/update/pricing/:id` | On editing price inline | Updates `billdetail_id`. |

### External dependencies
- `moment-timezone`.
- `react-i18next`, `react-router-dom`.
- Stripe (indirectly via backend with `payment/link`).

### Implementation notes
- Very large component (1220 lines) — technical debt to split it up.
- The bill id comes via `location.state`; if the user refreshes the page, it is lost and the component breaks because `id` becomes undefined.
- The credit card fee calculation is done on the frontend in `handlePaymentLink` — duplicates logic that should live in the backend.
- Price format hardcoded to `es-CO` (`Intl.NumberFormat('es-CO', ...)`) — does not respect the user's locale.
- Cross-links: [[Calendar]], [[Search Appointment]], [[Transactions]], [[Sales Tips]].
