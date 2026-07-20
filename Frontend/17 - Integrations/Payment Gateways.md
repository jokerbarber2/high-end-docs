---
title: Payment Gateways
tags: [barberlytics, frontend, integrations, feature]
updated: 2026-07-20
type: feature
---
# Payment Gateways

## Description

Barberlytics Web integrates with several payment gateways for different purposes:

| Gateway | Purpose | Screen | Backend endpoint |
|---|---|---|---|
| **Stripe** | Process the location's payments (charge the barbershop's end customers) | [[Payment Integration]] (`/payment-integration`) | `settings/stripe`, `settings/stripe/account` |
| **Bold** | Tokenize the owner's cards to charge the Barberlytics subscription | [[Manage Payment Method]] (`/settings/manage-payment`) | `payment-methods`, `payment-methods/register/token/card` |
| **Physical POS terminal** | Charge in the barbershop with a physical reader (TPN + auth key) | [[Payment Devices]] (`/devices`) | `devices/pos` |

All three live in the Settings module but fulfill different roles:
- Stripe = the barbershop charges its customers.
- Bold = Barberlytics charges the barbershop.
- POS = complementary physical terminal.

## Stripe

### Frontend
- `src/components/Migrar/screens/Settings/PaymentIntegration.jsx`.
- Only the **API keys** (`stripe_public_key`, `stripe_secret_key`) are collected and sent to the backend.
- The Stripe SDK (`@stripe/stripe-js`) is **not used** in the frontend. All processing goes through the backend.
- The "Test connection" button does `POST settings/stripe/account` to validate credentials.

### Endpoints
| Verb | Path | Use |
|-------|------|-----|
| GET   | `settings/stripe` | Fetch current keys |
| POST  | `settings/stripe` | Save keys |
| POST  | `settings/stripe/account` | Connection test |

### Notes
- Only test mode is supported today (the links point to `dashboard.stripe.com/test/apikeys`).
- The keys are stored per location (`app.locationId`).

## Bold (subscription gateway)

### Frontend
- `src/components/Migrar/screens/Settings/ManagePaymentMothodScreen.jsx`.
- `src/components/atoms/RightModal/BodyBillingPayModal.jsx` — form that redirects to the external gateway.
- Utilities: `src/utils/BoldSelect.jsx`, `src/utils/BoldLogin.jsx` (`Logout` — not to be confused with the gateway).

### Flow
1. The user clicks "Add payment method" → a modal with data opens.
2. On confirming, they are redirected to the Bold gateway with the transaction parameters.
3. Bold processes and returns to the same `/settings/manage-payment` with query params:
   - `responseCode`, `transactionReferenceId`, `transactionNumber`, `batchNumber`, `cardType`, `cardLast4Digit`, `transactionId`, `responseApprovalCode`, `RRN`, `totalAmount`, `amount`, `responseCardToken`, `consumerId`.
4. The frontend reads the params, validates `responseCode === "200"`, and does `POST payment-methods/register/token/card` with the whole body.
5. It then clears the query params with `handleResetParams`.

### Endpoints
| Verb | Path | Use |
|-------|------|-----|
| GET   | `payment-methods` | List cards |
| POST  | `payment-methods/register/token/card` | Register the gateway token |
| PUT   | `/payment-methods/payment-default/:cardId` | Set default |
| DELETE| `payment-methods/:id` | Delete |

### Notes
- Bold is a Colombian gateway; the field names (RRN, batchNumber, transactionReferenceId) are specific to its API.
- The exact redirect URL lives in `BodyBillingPayModal.jsx` (not analyzed line by line here).

## Physical POS terminal

### Frontend
- `src/components/Migrar/screens/Settings/PaymentDevicesScreen.jsx`.

### Data
Each `devicepos` stores `name`, `sn` (serial), `tpn` (Terminal Product Number), `authkey`, and `location_id`.

### Endpoints
| Verb | Path | Use |
|-------|------|-----|
| GET   | `devices/pos` | List |
| POST  | `devices/pos` | Create |
| PUT   | `devices/pos/:id` | Update |
| DELETE| `devices/pos/:id` | Delete |

### Notes
- The physical terminal probably communicates with Barberlytics via the backend through a webhook or polling — there is no direct integration from the browser.

## Cross-links
- [[Payment Integration]]
- [[Manage Payment Method]]
- [[Payment Devices]]
- [[Credit Card]]
- [[Billing Details]]
