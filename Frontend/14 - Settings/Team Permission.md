---
title: Team Permission
tags: [barberlytics, frontend, settings, feature]
updated: 2026-07-20
type: feature
---
# Team Permission

## Route

`/team-permission`

## Functional

### Description
Configuration of permissions per role (commission barber, rent barber, reception, location admin, owner). It is organized into tabs, and each tab presents a matrix of checkboxes by module → action (view/create/update/delete). Each role has its own screen.

### Flows
1. Owner or Admin goes to `/team-permission`.
2. Tabs are rendered based on `app.profile`:
   - If `app.profile === 3` (Owner): 5 tabs (Admin, Commission, Rent, Reception, Owner).
   - Otherwise: 3 tabs (Commission, Rent, Reception).
3. Each sub-screen loads its permissions via its own `GET` (pattern `PermissionScreen*`).
4. The user checks/unchecks checkboxes. `setHasChange(true)` enables saving.
5. Click on the global footer's "Save" → `setSendForm(randomNumber())`, which triggers the active sub-screen's submit.
6. Each sub-screen listens for `sendForm` and does a `POST` with its matrix.

**Alternative flows / edge cases**
- If there are no changes, the save button triggers nothing.
- The active tab is passed via the URL param `:screen` (if provided).

### Roles with access
- **Owner** (profile 3 per the logic) — yes, all tabs.
- **Admin** (profile 2) — yes, limited tabs.
- **Manager** — per `app.permissions["settings/permissions/company"]?.includes("update")`.
- **Receptionist / Barbers** — no.

### Sub-features / actions
- Toggle permissions per module per role.
- Save changes (global footer).

---

## Technical

### Components
- `src/components/Migrar/screens/Settings/PermissionsForm/PermissionsFormTabs.jsx` — container with tabs.
- `PermissionScreenAdmin.jsx`, `PermissionScreenCommission.jsx`, `PermissionScreenRent.jsx`, `PermissionScreenReception.jsx`, `PermissionScreenOwner.jsx`.
- `PermissionsForm/dict.js` — module/action dictionary.
- `TabsNavigationsList`, `HeaderViewScreen`.

### State & contexts
- `AppContext` — `app.profile`.
- `useParams` — `id`, `screen`.
- Local state: `sendForm`, `hasChange`.

### Endpoints consumed
| Verb | Path | When | Notes |
|-------|------|--------|-------|
| GET   | `settings/permissions/...` | On mount of each sub-screen | The exact endpoint varies by role. |
| POST  | `settings/permissions/...` | On save | Sends the full matrix. |

### External dependencies
- `react-i18next`, `react-router-dom` `useParams`.

### Implementation notes
- The "remote submit" pattern (`sendForm` as a random number, `hasChange` as a flag) is specific to the project.
- Cross-links: [[Settings Root]], `08 - Team` module.
