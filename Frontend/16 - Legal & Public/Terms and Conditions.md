---
title: Terms and Conditions
tags: [barberlytics, frontend, legal-public, feature]
updated: 2026-07-20
type: feature
---
# Terms and Conditions

## Route

`/terms/terms-and-conditions`

## Functional

### Description
Public screen that displays the platform's legal Terms and Conditions. It can be accessed without authentication (from the link in the login) or during the policy acceptance flow of signup/verify OTP. The text comes from the backend and can be viewed in Spanish or English.

### Flows
1. The user navigates to `/terms/terms-and-conditions` (or clicks from login).
2. `localStorage.language` is read (default `es`).
3. `GET configuration/public-policies` returns both policy types.
4. The record with `policy_type === "Terms and Conditions"` is filtered and `policy_content_spanish` or `policy_content` is shown based on the language.
5. The HTML is injected with `dangerouslySetInnerHTML` in `.text-links-policies-barber`.
6. Bottom buttons:
   - "Continue" → navigates to `/terms/privacy-policies`.
   - "Back" → navigates to `/authenticate`.
7. The top-right language selector (ES/EN) refreshes the view.
8. The floating `?` button in the footer navigates to `/authenticate/contact`.

**Alternative flows / edge cases**
- If the backend responds with an error → SweetAlert with `error.data.message`.
- The code stores the entire policies object and overwrites `TyC` with the last match of the loop (it works because there is only one).

### Roles with access
- **Public** — anyone without a session.

### Sub-features / actions
- Change language.
- Navigate to Privacy Policies.
- Return to login.
- Open contact.

---

## Technical

### Components
- `src/components/pages/TermsAndConditionsScreen.jsx`.
- `src/components/atoms/Buttons/ButtonPrimary`, `ButtonLink`.
- `src/components/theme/Barberlytics/pages/Container.jsx` — layout with i18n + dark mode.

### State & contexts
- Local state: `loader`, `language`, `TyC`.
- No `AppContext` (public screen without login).

### Endpoints consumed
| Verb | Path | When | Notes |
|-------|------|--------|-------|
| GET   | `configuration/public-policies` | On mount | Public endpoint, no auth. Returns `Terms and Conditions` and `Privacy Policies`. |

### External dependencies
- Direct `axios` (no `useFetch`).
- `sweetalert2` for errors.
- `react-i18next`, `react-router-dom`, MUI `CircularProgress`.

### Implementation notes
- Uses `env.urlBackend` directly — any host change requires a rebuild.
- Footer with Webtronick attribution — see [[Footer]].
- Cross-links: [[Privacy Policies]], [[Policies]] (editor).
