---
title: OTP Verification
tags: [barberlytics, frontend, auth, feature]
updated: 2026-07-20
type: feature
---
# OTP Verification

## Route

`/authenticate/verifyotp`

## Functional

### Description
Second step of the login: the user enters the 6-digit OTP code that arrived on their phone. Here the login is completed, token/user/locations/configuration are stored in `localStorage` and shared cookies, and — depending on the user's state — policies are shown or a company is selected.

### Flows
1. The user arrives from Login (or from `/change-number/:id` with `state.sendCode` to show a "code resent" banner).
2. `phone` is read from `localStorage` and the "Confirm your number" screen is shown.
3. The user enters the 6-digit code (`fotp`) and presses "Confirm".
4. A `POST /verifylogin` is made with `{ fuser, fotp }`.
5. If `companies.length > 0`, a modal opens to choose the company and the request is resent with `company_id`.
6. On success, the following are stored in `localStorage`: `token`, `user`, `username`, `userPhoto`, `numberInformation` (double base64), `profile`, `profiles`, `locationId`, `locations`, `company`, `showUpload`, `currency`, `country`, `formatHour`, `defaultFormatHour`, `timezone`, `weekStart`, `customerNotifications`, `startHour`, `endHour`, `timeSlot`. And in cookies (`bl_*`) to share with the cross-subdomain kiosk.
7. If `action === "ACCEPT_POLICIES"`, the terms and then the privacy policy are shown; on acceptance a `POST /configuration/policy-acceptance` is made and the app navigates based on profile.
8. Final redirect:
   - `profile <= 3` → `/`
   - `profile 5|6` with `showUpload === true` → `/authenticate/import-customer`
   - All other cases → `/calendar`

**Alternative flows / edge cases**
- "Resend code" resends using `POST /login` with the same phone.
- Error `0276` → opens the `SubscriptionExpired` modal; the modal footer navigates to `/plans-subscription` with `state: { isUpdatePlan: true, phone }`.
- "back" button returns to `/authenticate`.
- If the user already has `user` and `token` on mount, they are redirected directly (`/calendar` for profiles 5/6, `/` for the rest).

### Roles with access
- **Owner** (profile 1) — yes
- **Admin** (profile 2) — yes
- **Manager** (profile 3) — yes
- **Receptionist** (profile 4) — yes
- **Barber** (profile 5) — yes
- **Barber (self-employed)** (profile 6) — yes

### Sub-features / actions
- Confirm OTP (`POST /verifylogin`).
- Resend OTP (`POST /login`).
- Company selection (modal with `SimpleCardSelectable`).
- Policy and terms acceptance (`POST /configuration/policy-acceptance`).
- `SubscriptionExpired` modal to redirect to plan purchase.

### Endpoints consumed
| Verb | Route | When | Notes |
|-------|------|--------|-------|
| POST  | `{urlBackend}/verifylogin` | Confirm OTP | Body: `{ fuser, fotp, company_id? }`. |
| POST  | `{urlBackend}/login` | Resend code | Body: `{ fuser }`. |
| POST  | `{urlBackend}/configuration/policy-acceptance` | Accept T&C + Privacy | Body: `{ user, user_tyc_acceptance:1, user_policy_acceptance:1 }`. `user` comes from the decoded `numberInformation` (`atob(atob(...))`). |

---

## Technical

### Components
- `src/components/pages/VerifyOTP.jsx` — screen and all the logic.
- `src/components/Migrar/componentes/Inputs/InputText/InputTextValidate` — code input.
- `src/components/atoms/CentralModal/CentralModal` — company selection and expired subscription modals.
- `src/components/Migrar/screens/Subscriptions/SubscriptionExpired` — modal content when error `0276`.
- `src/components/Migrar/componentes/simpleCardSelectable/SimpleCardSelectable` — each card in the companies modal.

### State & contexts
- `useState`: `TyC`, `phone`, `error`, `loader`, `privacy`, `language`, `showPoliciesTerms`, `showPoliciesPrivacy`, `company`, `otp`, `companies`, `modalCompanies`, `modalDeleteService`.
- `useLocation`: to read `sendCode` (code-resent flag from ChangeNumber).
- `useForm` to validate the OTP (`required`, `minLength: 6`, `maxLength: 6`).
- `Logout` from `src/utils/BoldLogin` — used if policy acceptance fails.

### External dependencies
- `axios`, `react-hook-form`, `react-i18next`, MUI.
- Shared cross-subdomain cookies (`.barberlytics.com`) for the kiosk.
- Double `btoa`/`atob` over `numberInformation` (not real encryption, just obfuscation).

### Implementation notes
- **Technical debt**: when parsing locations with `profile <=3`, if `locations.length === 1` it takes `locations[0].location_id`, but if it is 0 it fails (`locations[0]` is `undefined`). Consider a guard.
- **Technical debt**: `error.response.data.message` in the `.catch` can crash if there is no `response` (network error). No guard.
- `localStorage.setItem('locations', JSON.stringify(responseData.locations))` — if `locations` comes back `null`, it is stored literally.
- Two floating help buttons are rendered (one in the `footer-branch` and another loose one) — appears to be a visual bug.
- Cross-links: [[Login]], [[Change Number]], [[Import Customer Onboarding]], [[Plans]], [[Buy Subscription]].
