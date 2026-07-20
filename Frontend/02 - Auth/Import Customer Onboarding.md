---
title: Import Customer Onboarding
tags: [barberlytics, frontend, auth, feature]
updated: 2026-07-20
type: feature
---
# Import Customer Onboarding

## Route

`/authenticate/import-customer`

## Functional

### Description
Onboarding screen for barbers (profiles 5/6) shown after login when the backend indicates `showUploadClients === true`. It invites the barber to import their existing customer base into the system or postpone the task for later.

### Flows
1. After verifying the OTP successfully (see [[OTP Verification]]) and with `profile ∈ {5,6}` and `showUpload === "true"`, the user is redirected here.
2. The user sees the welcome title, an illustrative icon (`importCustomers.svg`), and two motivational texts.
3. Option A: presses "Import Clients" → `window.location.href = "/customers/import"` (full reload to the importer inside the authenticated app).
4. Option B: presses "Do it later" → `POST /charge-customer/user-update` with an `Authorization` header. On success, navigates to `/calendar`.

**Alternative flows / edge cases**
- If there is no `token` in `localStorage`, `Authorization` is sent as an empty string — the backend will reject it.
- Floating help button → `/authenticate/contact` (relative route `contact`).
- If the `POST` fails, an `Alert` is shown with the translated message.

### Roles with access
- **Owner** (profile 1) — no (never reached through the OTP flow)
- **Admin** (profile 2) — no
- **Manager** (profile 3) — no
- **Receptionist** (profile 4) — depends on `showUpload` (uncommon)
- **Barber** (profile 5) — yes
- **Barber (self-employed)** (profile 6) — yes

### Sub-features / actions
- Import customers (redirects to the internal importer).
- Mark "do it later" (calls the backend so the onboarding is not shown again).
- ES/EN language switch.

### Endpoints consumed
| Verb | Route | When | Notes |
|-------|------|--------|-------|
| POST  | `{urlBackend}/charge-customer/user-update` | On "Do it later" | Empty body `{}`. Header `Authorization: <token>`. On success navigates to `/calendar`. |

---

## Technical

### Components
- `src/components/pages/Customers/ImportCustomerI.jsx` — complete screen.
- `ButtonPrimary`, `ButtonLink` (atoms).
- SVG asset `src/assets/img/icons/actions/importCustomers.svg` imported as a component.

### State & contexts
- `useState`: `loader`, `language`, `error`.
- `useTranslation` for i18n.
- Does not consume its own contexts.

### External dependencies
- `axios`, `react-i18next`, MUI.

### Implementation notes
- **UX bug**: `importClient` uses `window.location.href` instead of `nav()`, causing a full reload — probably intentional to force a re-init of the authenticated `App`.
- **Bug**: in `doItLater`, when `success === true` the function does not set `setLoader(true)` before the request (it starts at `false` and ends at `false`) — the spinner is never shown during the request.
- Cross-links: [[OTP Verification]], [[Customers Import]] (pending, in folder 07 - Customers).
