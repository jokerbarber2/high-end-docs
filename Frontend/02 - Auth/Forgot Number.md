---
title: Forgot Number
tags: [barberlytics, frontend, auth, feature]
updated: 2026-07-20
type: feature
---
# Forgot Number

## Route

`/authenticate/forgot-number`

## Functional

### Description
Screen to recover the number associated with an account when the user no longer has access to the phone. It sends an email to the registered address with the link/instructions to change the number.

### Flows
1. The user navigates from the Login ("Forgot Number?" link).
2. They enter their email in the `TextField` (email pattern + max 80 characters).
3. They press "Send Mail" — a `POST /forgot-number` is made.
4. If `success: true`, the screen switches to the "Check your email" view with a success `Alert`.
5. From that view they can resend the email with the same button or ask for direct help.

**Alternative flows / edge cases**
- "I can't get the email" button → `/authenticate/contact`.
- "back" button → `/authenticate`.
- The backend may send an email associated with the account containing the link to change the number, which lands on `/change-number/:id` (see [[Change Number]]).

### Roles with access
- **Owner** (profile 1) — yes
- **Admin** (profile 2) — yes
- **Manager** (profile 3) — yes
- **Receptionist** (profile 4) — yes
- **Barber** (profile 5) — yes
- **Barber (self-employed)** (profile 6) — yes

### Sub-features / actions
- Send email with instructions.
- Resend (submit the same form from the follow-up view).
- Go to contact if the email does not arrive.

### Endpoints consumed
| Verb | Route | When | Notes |
|-------|------|--------|-------|
| POST  | `{urlBackend}/forgot-number` | On submit | Body: `{ email }`. |

---

## Technical

### Components
- `src/components/pages/ForgotNumber.jsx` — complete screen.
- MUI `TextField` (does not use `InputEmail`), with `register` from `react-hook-form`.
- `ButtonPrimary`, `ButtonOutline`, `ButtonLink` (atoms).

### State & contexts
- `useState`: `loader`, `error`, `language`, `sendEmail`, `email`, `showMessageSucces`.
- `useForm` for basic email validation.
- `useTranslation` for i18n.

### External dependencies
- `axios`, `react-hook-form`, `react-i18next`, MUI.

### Implementation notes
- **Bug**: in the `.then` with `success === false`, it calls `setError(t(error.response.data.message))` but `error` is out of scope (only defined in the `.catch`). It throws a `ReferenceError`.
- The second form (the "check your email" view) calls `handleFormForgotNumber` again, acting as a "resend" — there is no dedicated endpoint.
- Cross-links: [[Login]], [[Contact]], [[Change Number]].
