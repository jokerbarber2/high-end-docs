---
title: Settings Root
tags: [barberlytics, frontend, settings, feature]
updated: 2026-07-20
type: feature
---
# Settings Root

## Route

`/settings`

## Functional

### Description
Master configuration menu of the application. It groups the links to each settings screen by blocks (Account setup, Team, Sales, Notifications, Client satisfaction). The content changes based on the user's `profile`:
- **Owner (1) and Admin (2)** see everything except delete-account.
- **Manager (3) and Receptionist (4)** see a subset filtered by `app.permissions` and both can delete the account.
- **Barbers (5, 6)** only see the `Time Format` selector and the delete-account button.

### Flows
1. The user goes to `/settings` from the side menu.
2. `app.profile` and `app.permissions` are read to decide which blocks to render.
3. For barbers, `GET /settings/timeformat/params` and `GET /settings/timeformat` are requested to prefill the time format select.
4. Click on any item → navigates to the child route (`/business-details/:id`, `/settings/billing-details`, etc.).
5. Click on "Delete Account" → opens a `CentralModal` with textual confirmation (`delete account` / `eliminar cuenta`).

**Alternative flows / edge cases**
- The `Billing Details` link for owner has a buggy href: `to="//settingssettings/billing-details"` (double slash and double prefix). Technical debt.
- The `Team` block in the owner view duplicates the `Commission` link twice (visible bug).
- The `Notifications Center` link only appears if `app.profile === 1 || 2 || 3` (it is not shown for 4).
- The `Client Satisfaction` link (`/client-satisfaction`) points to a route that **does not exist** in `Router.jsx`.

### Roles with access
- **Owner** (profile 1) — yes, full view.
- **Admin** (profile 2) — yes, full view.
- **Manager** (profile 3) — yes, view filtered by permissions + delete-account.
- **Receptionist** (profile 4) — yes, very reduced view + delete-account.
- **Barber** (profile 5) — yes, only TimeFormat + delete.
- **Barber (self-employed)** (profile 6) — yes, only TimeFormat + delete.

### Sub-features / actions
- Navigate to each settings sub-screen.
- Change time format (12h / 24h) and save with `PUT /settings/timeformat` (barbers only).
- Open the delete-account modal with confirmation-text validation.
- Run `deleteMethod('unsuscribe-users/:userId')` when the text is valid.

---

## Technical

### Components
- `src/components/Migrar/screens/Settings/SettingsScreen.jsx` — main screen.
- `src/components/atoms/CentralModal/CentralModal.jsx` — delete confirmation modal.
- `src/components/Migrar/componentes/Inputs/InputText/InputTextValidate.jsx` — confirmation-text input.
- `src/components/atoms/Buttons/ButtonPrimary` / `ButtonOutline`.

### State & contexts
- `AppContext` — `app.profile`, `app.company`, `app.locationId`, `app.permissions`.
- `useForm` (react-hook-form) for the confirmation input.
- Local state: `showDeleteModal`, `deleteConfirmationText`, `selectedValue` (time format), `timeFormat`.

### Endpoints consumed
| Verb | Path | When | Notes |
|-------|------|--------|-------|
| GET   | `/settings/timeformat/params` | On mount (profile > 4 only) | Returns options 12 / 24. |
| GET   | `/settings/timeformat` | After params | The user's current value. |
| PUT   | `/settings/timeformat` | On save (barber) | Updates `formatHour` in `AppContext`. |
| DELETE| `/unsuscribe-users/:userId` | On confirming delete-account | Sends `confirmation_text`. |

### External dependencies
- `react-i18next` for translations (ES/EN).
- `react-hook-form`, `react-router-dom` (`NavLink`).

### Implementation notes
- Known bugs:
  - `NavLink to="//settingssettings/billing-details"` in the Owner block — does not navigate correctly.
  - Duplicate `Commission` link in the Owner's Team block.
  - The `/client-satisfaction` route does not exist.
- The profile logic uses loose comparisons (`app.profile === 1 || app.profile === 2`) without constants; error-prone.
- Cross-links: [[Delete Account]], [[Business Details]], [[Billing Details]], [[Payment Devices]], [[Online Booking]], [[Sales Taxes]], [[Sales Pricing]], [[Notifications Center]].
