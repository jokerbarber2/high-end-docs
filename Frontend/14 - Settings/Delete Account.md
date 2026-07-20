---
title: Delete Account
tags: [barberlytics, frontend, settings, feature]
updated: 2026-07-20
type: feature
---
# Delete Account

## Route

`internal` — not a standalone route; it is a modal inside `/settings` (`SettingsScreen`).

## Functional

### Description
Allows the user to permanently delete their Barberlytics account. It is an irreversible action that requires text confirmation (`delete account` in English or `eliminar cuenta` in Spanish). For the owner (`profile === 3`), the modal shows extra warnings about the subscription and the impossibility of re-registering.

### Flows
1. The user (barber, receptionist, manager, or owner) goes to `/settings`.
2. They see the "Delete Account" block with a red border.
3. Click → a `CentralModal` opens with:
   - A different title depending on whether `app.profile === 3` (owner) or not.
   - Warnings (irreversible, loss of subscription, impossibility of re-registration for owner).
   - An `InputTextValidate` input with a placeholder depending on the language.
4. The user types the exact confirmation phrase.
5. Click "Delete permanently":
   - Validates `isDeleteTextValid(value)` — case-insensitive against `"delete account"` or `"eliminar cuenta"`.
   - If it does not match → error toast `settings.deleteLabel`.
   - If it matches → `DELETE unsuscribe-users/:userId` with body `{ confirmation_text: <text> }`.
6. On success → `window.location.href = '/authenticate'` (hard logout).

**Alternative flows / edge cases**
- The helper `getDeleteConfirmText()` looks at `i18n.language?.startsWith('es')` to choose the placeholder.
- The "Delete" button has a custom red style (`var(--light-secondary-red)`).
- The modal closes without deleting if the user cancels.

### Roles with access
- **Manager (3)** — yes, with special "OwnerTitle" copy.
- **Receptionist (4)** — yes (block visible in the `profile === 3 || 4` view).
- **Barbers (5, 6)** — yes (block visible in the `profile > 4` view).
- **Owner (1) and Admin (2)** — **no** (the block is not in their branch of `SettingsScreen`).

### Sub-features / actions
- Confirm text and delete.
- Cancel.

---

## Technical

### Components
- `src/components/Migrar/screens/Settings/SettingsScreen.jsx` — contains the modal (lines ~547-641).
- `src/components/atoms/CentralModal/CentralModal.jsx`.
- `src/components/Migrar/componentes/Inputs/InputText/InputTextValidate`.
- `ButtonOutline`, `ButtonPrimary`.

### State & contexts
- `AppContext` — `app.profile`, `app.company`.
- `useForm` — for the confirmation input (with custom `validate`).
- Local state: `showDeleteModal`, `deleteConfirmationText`.

### Endpoints consumed
| Verb | Path | When | Notes |
|-------|------|--------|-------|
| DELETE| `unsuscribe-users/:userId` | On confirm | Sends `{ confirmation_text }`. |

### External dependencies
- `react-i18next`, `react-hook-form`.

### Implementation notes
- The endpoint has a backend typo: `unsuscribe-users` (the correct spelling would be `unsubscribe-users`).
- On success it does `window.location.href` to force a full reload (avoids stale state in `AppContext`).
- There is no dedicated screen — everything lives in `SettingsScreen`. If it is split out in the future, it goes in its own route.
- Cross-links: [[Settings Root]], `02 - Auth` (for the return to login).
