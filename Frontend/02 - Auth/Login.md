---
title: Login
tags: [barberlytics, frontend, auth, feature]
updated: 2026-07-20
type: feature
---
# Login

## Route

`/authenticate`

## Functional

### Description
Entry screen for Barberlytics Web. The user enters their phone number to receive an OTP code and authenticate. It is the platform's main gateway for every profile and also holds the links to "forgot your number", create an account, and support contact.

### Flows
1. The user lands on `/authenticate`. If a `token` already exists in `localStorage`, they are redirected automatically to `/`.
2. They select a language (ES/EN) from the top-right dropdown — it is persisted in `localStorage.language`.
3. They enter the phone number in `InputPhone` (country code + number).
4. They press the "Login" button — a `POST /login` is made with the `fuser` field.
5. If the response returns `success: true`, `phone` is stored in `localStorage` and the app navigates to `/authenticate/verifyotp`.
6. If it fails, an `Alert` is shown with the translated message for the error code.

**Alternative flows / edge cases**
- Error `0005` in the response: redirects to `/authenticate/blocked` (blocked user).
- `ERR_NETWORK`: shows "Network Error" untranslated.
- Error 500: shows the raw message from the backend.
- "Forgot Number?" button → `/authenticate/forgot-number`.
- "Start Now" button → `/authenticate/signup`.
- "Privacy Policy and Terms" link → `/terms/terms-and-conditions`.
- Floating help button (bottom-right corner) → `/authenticate/contact`.

### Roles with access
- **Owner** (profile 1) — yes
- **Admin** (profile 2) — yes
- **Manager** (profile 3) — yes
- **Receptionist** (profile 4) — yes
- **Barber** (profile 5) — yes
- **Barber (self-employed)** (profile 6) — yes

### Sub-features / actions
- ES/EN language switch (persists in `localStorage`).
- Request OTP code (POST to the backend).
- Navigate to forgot-number, signup, contact, and terms.
- Dark mode detection via `prefers-color-scheme` or `localStorage.theme` to vary the logo.

---

## Technical

### Components
- `src/components/pages/Login.jsx` — main login screen.
- `src/components/Migrar/componentes/Inputs/InputPhone/InputPhone` — phone input with country selector.
- `src/components/atoms/Buttons/ButtonPrimary`, `ButtonOutline`, `ButtonLinkInline` — layout buttons.
- `src/components/theme/Barberlytics/pages/Container.jsx` — parent layout that initializes i18n and dark mode.

### State & contexts
- `useState`: `error`, `loader`, `language`.
- `useForm` (react-hook-form) to validate and capture `fuser`.
- Does not consume its own contexts; it does use `react-i18next` (`useTranslation("global")`).

### Endpoints consumed
| Verb | Route | When | Notes |
|-------|------|--------|-------|
| POST  | `{urlBackend}/login` | On form submit | Body: `{ fuser }`. A `success` response stores `phone` and navigates to OTP. Error code `0005` → `blocked` screen. |

### External dependencies
- `axios` for HTTP calls.
- `react-hook-form` for validation.
- `react-i18next` for translations.
- MUI (`@mui/material`) for `Alert` and `CircularProgress`.
- Conditional logo based on dark mode (`logo.png` / `logo_black.png`).

### Implementation notes
- There is no Firebase integration on this screen; the OTP is requested from the backend itself.
- The token is not issued here, only the code request is sent. Token storage happens in [[OTP Verification]].
- `error.response.data.message` is accessed without checking existence — it fails if `error.response` is `undefined` (edge case when the backend returns 500 with no body).
- Cross-links: [[OTP Verification]], [[Signup]], [[Forgot Number]], [[Contact]], [[Blocked User]].
