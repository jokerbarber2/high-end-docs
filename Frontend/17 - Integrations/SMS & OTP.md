---
title: SMS & OTP
tags: [barberlytics, frontend, integrations, feature]
updated: 2026-07-20
type: feature
---
# SMS & OTP

## Description

The Barberlytics Web authentication flow is based on an OTP (One-Time Password) sent by SMS. **The SMS is sent from the own backend**, not from Firebase Auth or Twilio directly from the frontend. The frontend only:
1. Asks the backend to send the OTP.
2. Receives the code from the user.
3. Verifies the code against the backend.
4. Stores the token and session data.

Firebase Auth **does not** take part in this flow (although `FirebaseUtil.jsx` has `signInAnonymously` helpers with no active use).

## Full flow

### 1. Initial login
`src/components/pages/Login.jsx`

1. The user enters `fuser` (phone number) in `InputPhone`.
2. Submit → `axios POST env.urlBackend + '/login'` with `{ fuser }`.
3. If `response.data.success`:
   - Stores `phone` in `localStorage`.
   - Navigates to `/authenticate/verifyotp`.
4. Known errors:
   - `error.response.data.message === "0005"` → navigates to `/authenticate/blocked`.
   - Any other → shows an alert with `t(error.response.data.message)`.

### 2. OTP verification
`src/components/pages/VerifyOTP.jsx`

1. The user enters the 6-digit code in `fotp`.
2. Submit → `axios POST env.urlBackend + '/verifylogin'` with `{ fuser: <phone>, fotp: <code> }`.
3. If there are multiple `companies`, it opens a `CentralModal` to choose. It then resends with `company_id`.
4. If the login is successful, `responseData` includes:
   - `token`, `user`, `username`, `userPhoto`, `numberInformation`, `profiles`, `profile`, `locations`, `company`.
   - `currency`, `country`, `formatHour`, `timezone`, `weekStart`, `customerNotifications`, `startHour`, `endHour`, `timeSlot`.
   - `showUploadClients`, `action` (for example `"ACCEPT_POLICIES"`).
5. Stores everything in `localStorage` + `bl_*` cookies with the `.barberlytics.com` domain (for the cross-subdomain kiosk).
6. If `action === "ACCEPT_POLICIES"`, it shows T&C + Privacy inline and calls `POST /configuration/policy-acceptance` on confirmation.
7. If there are no pending policies, it navigates based on `profile`:
   - `<= 3` → `/`.
   - `> 3` with `showUploadClients` → `/authenticate/import-customer`.
   - Others → `/calendar`.

### 3. Resend code
In `VerifyOTP.jsx`, the "Resend code" button does `POST /login` again with the stored `fuser`.

### 4. Change number
`src/components/pages/ChangeNumberScreen.jsx` (route `/change-number/:id`) — a similar flow to change an existing user's phone.

### 5. Forgot number
`src/components/pages/ForgotNumber.jsx` (route `/authenticate/forgot-number`) — lets the user contact support to recover access.

## Backend endpoints

| Verb | Path | Payload | Response |
|-------|------|---------|-----------|
| POST  | `/login` | `{ fuser }` | Success → OTP was sent. |
| POST  | `/verifylogin` | `{ fuser, fotp, company_id? }` | Token + session. |
| POST  | `/configuration/policy-acceptance` | `{ user, user_tyc_acceptance, user_policy_acceptance }` | Confirms acceptance. |

## Firebase's role

- It is **not** Firebase Auth that sends the SMS. It is the own backend (probably using Twilio or some provider behind the scenes).
- Firebase is used in parallel only for push notifications (FCM) — see [[Firebase]].
- If the backend changes its SMS provider, the frontend requires **no** changes.

## Local storage post-login

**localStorage**:
- `token`, `user`, `username`, `userPhoto`, `numberInformation` (double-base64), `profiles`, `profile`, `company`, `locations`, `locationId`, `showUpload`, `currency`, `country`, `formatHour`, `defaultFormatHour`, `timezone`, `weekStart`, `customerNotifications`, `startHour`, `endHour`, `timeSlot`.

**Cookies** (`.barberlytics.com` domain if applicable):
- `bl_token`, `bl_user`, `bl_userPhoto`, `bl_company`, `bl_profile`, `bl_profiles`, `bl_locations`, `bl_timezone`, `bl_formatHour`, `bl_username`.

## Implementation notes

- The phone is stored with the `InputPhone` format (to be checked whether it is E.164 or local).
- The OTP has `minLength: 6, maxLength: 6` on the input.
- Error `0276` opens `SubscriptionExpired` in a `CentralModal` with a CTA to upgrade the plan.
- The `Logout()` helper of `src/utils/BoldLogin.jsx` handles logout by clearing `localStorage` and cookies.

## Cross-links
- [[Firebase]] — messaging (not auth).
- [[In-app Notifications]] — uses the FCM token associated at login.
- [[Terms and Conditions]], [[Privacy Policies]] — shown in `VerifyOTP` when `action === "ACCEPT_POLICIES"`.
