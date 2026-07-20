---
title: Privacy Policies
tags: [barberlytics, frontend, legal-public, feature]
updated: 2026-07-20
type: feature
---
# Privacy Policies

## Route

`/terms/privacy-policies`

## Functional

### Description
Public screen with the Privacy Policy. Very similar to [[Terms and Conditions]] in structure, with the same endpoint but filtering by `policy_type !== "Terms and Conditions"` (that is, any policy that is not T&C — in practice, `Privacy Policies`).

### Flows
1. The user navigates to `/terms/privacy-policies`.
2. Reads the language from `localStorage`.
3. `GET configuration/public-policies`.
4. Filters the element whose `policy_type !== "Terms and Conditions"` → shows `policy_content_spanish` or `policy_content`.
5. Buttons:
   - "Continue" → navigates to `/authenticate`.
   - "Back" → navigates to `/terms/terms-and-conditions`.

**Alternative flows / edge cases**
- The `!== "Terms and Conditions"` filter is fragile: if the backend adds another type, it would appear here. It should filter by `=== "Privacy Policies"`.

### Roles with access
- **Public**.

### Sub-features / actions
- Change language.
- View privacy content.
- Go to terms or to authenticate.

---

## Technical

### Components
- `src/components/pages/PrivacyPoliciesScreen.jsx`.
- Same atoms as [[Terms and Conditions]].

### State & contexts
- Local state: `loader`, `language`, `privacy`.

### Endpoints consumed
| Verb | Path | When | Notes |
|-------|------|--------|-------|
| GET   | `configuration/public-policies` | On mount | Public endpoint. |

### External dependencies
- `axios`, `sweetalert2`, `react-i18next`, MUI `CircularProgress`.

### Implementation notes
- Does not use `logoDark` (only `logo`), unlike TermsAndConditionsScreen.
- Cross-links: [[Terms and Conditions]], [[Policies]], [[Footer]].
