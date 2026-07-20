---
title: Blocked User
tags: [barberlytics, frontend, auth, feature]
updated: 2026-07-20
type: feature
---
# Blocked User

## Route

`/authenticate/blocked`

## Functional

### Description
Informational screen the user is redirected to when the backend returns the error code `0005` during login (blocked user). It tells them their account is disabled and offers to contact support.

### Flows
1. The user tries to sign in from `/authenticate`.
2. The backend responds with `error.response.data.message === "0005"`.
3. The Login screen navigates automatically to `/authenticate/blocked`.
4. The user sees the title and two explanatory paragraphs (`blockedUserComponent.subtitle1` and `subtitle2`).
5. They can press "Request Help" → navigates to `/authenticate/contact`.
6. They can press "back" → navigates to `/authenticate`.

**Alternative flows / edge cases**
- The screen is also accessible directly by URL (there is no guard).
- Floating help button → `/authenticate/contact`.

### Roles with access
- **Owner** (profile 1) — yes (if their account was blocked)
- **Admin** (profile 2) — yes
- **Manager** (profile 3) — yes
- **Receptionist** (profile 4) — yes
- **Barber** (profile 5) — yes
- **Barber (self-employed)** (profile 6) — yes

### Sub-features / actions
- ES/EN language switch.
- Go to Contact.
- Return to Login.

### Endpoints consumed
| Verb | Route | When | Notes |
|-------|------|--------|-------|
| —     | —    | —      | Purely informational screen; makes no requests. |

---

## Technical

### Components
- `src/components/pages/BlockedUser.jsx` — complete screen.
- `ButtonPrimary`, `ButtonLink`.

### State & contexts
- `useState`: `loader` (declared but never changed), `language`.
- `useTranslation`.

### External dependencies
- `react-i18next`, MUI (`CircularProgress`).

### Implementation notes
- The loader exists but is never activated (dead code).
- Cross-links: [[Login]], [[Contact]].
