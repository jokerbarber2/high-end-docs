---
title: Change Number
tags: [barberlytics, frontend, auth, feature]
updated: 2026-07-20
type: feature
---
# Change Number

## Route

`/change-number/:id`

## Functional

### Description
Public screen the user lands on from the email sent by [[Forgot Number]]. It lets them enter the new phone number to update the account identified by the `:id` in the URL, and then continues with the OTP flow.

### Flows
1. The user opens the link received by email → `/change-number/:id`.
2. They see the "Change phone" title and an `InputPhone`.
3. They enter the new number and press "Save".
4. A `POST /change-number/:id` is made with `{ fuser }`.
5. If `success: true`, it stores `phone` in `localStorage` and navigates to `/authenticate/verifyotp` with `state: { sendCode: true }` (so OTP shows the "code resent" banner).

**Alternative flows / edge cases**
- Error != 500 → shows the translated message.
- Error 500 → shows the raw message untranslated.
- "Go to login" button → `/authenticate`.
- Floating help button → `/authenticate/contact`.

### Roles with access
- **Owner** (profile 1) — yes
- **Admin** (profile 2) — yes
- **Manager** (profile 3) — yes
- **Receptionist** (profile 4) — yes
- **Barber** (profile 5) — yes
- **Barber (self-employed)** (profile 6) — yes
- Public (with a valid link) — yes

### Sub-features / actions
- Change the number associated with an account.
- ES/EN language switch.
- Navigate to login.

### Endpoints consumed
| Verb | Route | When | Notes |
|-------|------|--------|-------|
| POST  | `{urlBackend}/change-number/:id` | On submit | Body: `{ fuser }`. The `:id` comes from the URL (probably a token/hash from the email). |

---

## Technical

### Components
- `src/components/pages/ChangeNumberScreen.jsx` — complete screen.
- `InputPhone`, `ButtonPrimary`, `ButtonLink`.

### State & contexts
- `useState`: `loginForm` (unused, obsolete), `loader`, `error`, `language`.
- `useParams` for `:id`.
- `useForm` to capture `fuser`.
- `useTranslation`.

### External dependencies
- `axios`, `react-hook-form`, `react-i18next`, MUI.

### Implementation notes
- The `loginForm` state is declared and unused.
- `error.response.data.message` in the `.catch` can fail if there is no `response` (network error). No guard.
- Cross-links: [[Forgot Number]], [[OTP Verification]], [[Login]].
