---
title: Contact
tags: [barberlytics, frontend, auth, feature]
updated: 2026-07-20
type: feature
---
# Contact

## Route

`/authenticate/contact`

## Functional

### Description
Public contact/support form. It lets any user (authenticated or not) contact the Barberlytics team for help topics: blocked access, not receiving the email/OTP, subscription questions, etc.

### Flows
1. The user navigates to `/authenticate/contact` from any public screen (the floating help button or from Blocked/Forgot Number/Payment Declined).
2. They enter: `fullname`, `company`, `email`, `phone`, `description`.
3. On submit, a `POST /contact/support` is made with the normalized body (email in lowercase).
4. If `success: true`, a confirmation screen is shown with a green "Sent" button and a link to return to login.

**Alternative flows / edge cases**
- "back" button → `/authenticate`.
- Link on the success screen → `/authenticate`.

### Roles with access
- **Owner** (profile 1) — yes
- **Admin** (profile 2) — yes
- **Manager** (profile 3) — yes
- **Receptionist** (profile 4) — yes
- **Barber** (profile 5) — yes
- **Barber (self-employed)** (profile 6) — yes
- Public without an account — yes

### Sub-features / actions
- Submit the form to support.
- ES/EN language switch.

### Endpoints consumed
| Verb | Route | When | Notes |
|-------|------|--------|-------|
| POST  | `{urlBackend}/contact/support` | On submit | Body: `{ fullname, company, email, phone, description }`. Email is sent in lowercase. |

---

## Technical

### Components
- `src/components/pages/Contact.jsx` — complete screen.
- `InputTextValidate`, `InputEmail`, `InputPhone` from `src/components/Migrar/componentes/Inputs/*`.
- `ButtonPrimary`, `ButtonLink`.

### State & contexts
- `useState`: `loader`, `error`, `sendEmail`, `language`.
- `useForm` with validations (lengths, email pattern, `description` min 10 / max 500).
- `useTranslation`.

### External dependencies
- `axios`, `react-hook-form`, `react-i18next`, MUI.

### Implementation notes
- **Bug**: same pattern as the other auth screens — in the `.then` with `success === false`, `setError(t(error.response.data.message))` references `error` out of scope.
- Cross-links: [[Login]], [[Blocked User]], [[Forgot Number]], [[Payment Declined]].
