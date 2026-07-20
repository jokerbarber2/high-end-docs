---
title: Download App
tags: [barberlytics, frontend, subscription-billing, feature]
updated: 2026-07-20
type: feature
---
# Download App

## Route

`/download-app`

## Functional

### Description
Last screen of the purchase onboarding. It invites the user to download the mobile app (App Store / Play Store) or sign in from the web. It is purely informational.

### Flows
1. The user arrives from [[Buy Subscription]] (free flow) or from [[Payment Approved]].
2. The `Steps` component is shown with steps 1 and 2 completed and step 3 (Download App) active.
3. "Login" button → `/` (authenticated home).
4. App Store and Play Store links open the listing (currently placeholder URLs — see notes).
5. Bottom link to `https://www.barbelytics.com`.

**Alternative flows / edge cases**
- ES/EN language switch.
- There is no guard — anyone can land here via a direct URL.

### Roles with access
- Public (finishes the purchase onboarding) — yes

### Sub-features / actions
- Download the app from the stores.
- Go to the web login.
- Language switch.

### Endpoints consumed
| Verb | Route | When | Notes |
|-------|------|--------|-------|
| —     | —    | —      | Informational screen; makes no requests. |

---

## Technical

### Components
- `src/components/pages/Subscriptions/DownloadAppScreen.jsx` — complete screen.
- `src/components/Migrar/componentes/steps/Steps` — step indicator.
- `ButtonPrimary`.
- Assets: `src/assets/img/EN - appStore.jpg`, `src/assets/img/EN - playStore.jpg`.

### State & contexts
- `useState`: `loader` (never changes), `language`, `stepPosition`.
- `useTranslation`.

### External dependencies
- `react-i18next`, MUI.

### Implementation notes
- **Technical debt / TODO**: the store URLs are placeholders (`apps.apple.com/app/idXXXXXXXXX` and `play.google.com/.../com.tuapp`). **[verify]** the official URLs before release.
- **Text bug**: the bottom link points to `https://www.barbelytics.com` (missing the `r` — wrong domain).
- The images are English-only (`EN - appStore.jpg` / `EN - playStore.jpg`); there is no ES variant.
- Cross-links: [[Payment Approved]], [[Buy Subscription]], [[Login]].
