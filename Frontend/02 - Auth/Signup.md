---
title: Signup
tags: [barberlytics, frontend, auth, feature]
updated: 2026-07-20
type: feature
---
# Signup

## Route

`/authenticate/signup`

## Functional

### Description
Public form for a barbershop owner to create their Barberlytics account. It collects personal data, company details, country, and timezone; on submit it triggers the OTP flow with the number they entered.

### Flows
1. The user navigates to `/authenticate/signup` from the Login's "Start Now" button.
2. On mount, a `GET /signup` is made to load `timezones` and `countries` into the selects.
3. The user fills in: `name`, `lastname`, `company_name`, `email`, `username` (phone), `howManyBarbers`, `country`, `timezone`.
4. On submit, a `POST /signup` is made with the whole body.
5. If `success: true`, it stores `phone` (the `username`) in `localStorage` and navigates to `/authenticate/verifyotp`.
6. If it fails, it shows an `Alert` with the translated message.

**Alternative flows / edge cases**
- If `GET /signup` fails, countries/zones cannot be loaded and the form becomes unusable (there is no retry).
- "back" button returns to `/authenticate`.
- Floating help button → `/authenticate/contact`.

### Roles with access
- **Owner** (profile 1) — yes (public, creates the owner's account).
- **Admin** (profile 2) — no
- **Manager** (profile 3) — no
- **Receptionist** (profile 4) — no
- **Barber** (profile 5) — no
- **Barber (self-employed)** (profile 6) — no

### Sub-features / actions
- ES/EN language switch.
- Load country and timezone catalogs.
- Submit the registration request and trigger OTP.

### Endpoints consumed
| Verb | Route | When | Notes |
|-------|------|--------|-------|
| GET   | `{urlBackend}/signup` | On mount | Fetches `timezones` and `countries` for the selects. |
| POST  | `{urlBackend}/signup` | On submit | Body: `{ name, lastname, company_name, email, username, howManyBarbers, country, timezone }`. |

---

## Technical

### Components
- `src/components/pages/SignUp.jsx` — complete form.
- `InputTextValidate`, `InputEmail`, `InputPhone`, `InputSelect` from `src/components/Migrar/componentes/Inputs/*`.
- `ButtonPrimary`, `ButtonLink` from `src/components/atoms/Buttons/*`.

### State & contexts
- `useState`: `loader`, `error`, `timezones`, `countries`, `language`.
- `useForm` (react-hook-form) — validations: names letters + accents only, email format, phone via `InputPhone`, `howManyBarbers >= 0`.
- Does not consume its own contexts; only `useTranslation`.

### External dependencies
- `axios`, `react-hook-form`, `react-i18next`, MUI (`Alert`, `CircularProgress`).

### Implementation notes
- **Bug**: in the `.then` with `success === false`, it references `error.response.data.message` but `error` does not exist in that scope (only in the `.catch`). It throws a `ReferenceError`.
- The same `POST /signup` endpoint is used for the trial flow (see [[Buy Subscription]]) — the `BuySubscriptionScreen` reuses identical fields.
- Cross-links: [[Login]], [[OTP Verification]], [[Buy Subscription]].
