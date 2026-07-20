---
title: Payment Integration
tags: [barberlytics, frontend, settings, feature]
updated: 2026-07-20
type: feature
---
# Payment Integration

## Route

`/payment-integration`

## Functional

### Description
Configuration of the **Stripe** integration to process the location's payments. The Public Key and Secret Key (in test mode) are entered, and the connection with the business's Stripe account can be tested before saving.

### Flows
1. The user goes to `/payment-integration`.
2. If `app.locationId` is empty → it shows "Please select location" and loads nothing.
3. With a location: `GET settings/stripe` returns `stripe_public_key` and `stripe_secret_key` (if already configured).
4. The user pastes/edits the keys and clicks "Test connection":
   - `POST settings/stripe/account` with the current form keys (not yet saved).
   - If `success`: shows the toast "settings.connectionSuccess".
5. On save (submit) → `POST settings/stripe` with `stripe_public_key` + `stripe_secret_key`.
6. The `fa-circle-question` icons next to each input open a `CentralModal` with instructions and an image of where to find the key in the Stripe dashboard (`https://dashboard.stripe.com/test/apikeys`).

**Alternative flows / edge cases**
- No location selected: the right card shows `t("selectLocation")` in red.
- Only **Stripe** is supported in this release; there is no flow for Bold or other gateways here (Bold lives in `Manage Payment Method`).

### Roles with access
- **Owner** (profile 1) — yes.
- **Admin** (profile 2) — yes.
- **Manager** (profile 3) — yes (per `SettingsScreen`).
- **Receptionist / Barbers** — no.

### Sub-features / actions
- Test connection (without saving).
- Save connection.
- View help with an image to find each key.

---

## Technical

### Components
- `src/components/Migrar/screens/Settings/PaymentIntegration.jsx`.
- `InputTextValidate`, `CentralModal`, `ButtonOutline`, `ButtonPrimary`, `HeaderViewScreen`.
- Images: `assets/img/publicKeyStripe.png`, `secretKeyStripe.png`, `stripe.png`.

### State & contexts
- `AppContext` — `app.locationId`.
- `useForm` with `getValues` to read without submitting.
- Local state: `optionsVisible`, `modalTitle`, `modalDescription`, `formData`.

### Endpoints consumed
| Verb | Path | When | Notes |
|-------|------|--------|-------|
| GET   | `settings/stripe` | On mount with locationId | Returns `data[0]` with the keys. |
| POST  | `settings/stripe/account` | On "Test connection" | Validates against the Stripe API. |
| POST  | `settings/stripe` | On save | Persists the keys. |

### External dependencies
- **Stripe** — credentials only; the Stripe SDK is not used in the frontend, everything goes through the backend.
- `react-hook-form`, `react-i18next`.

### Implementation notes
- The keys are sent to the backend in plaintext; the backend must encrypt them.
- Test mode only (the links point to `dashboard.stripe.com/test/apikeys`).
- Cross-links: [[Settings Root]], [[Payment Gateways]], [[Credit Card]], [[Manage Payment Method]].
