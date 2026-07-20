---
title: Managers & Receptionists
tags: [barberlytics, frontend, team, feature]
updated: 2026-07-20
type: feature
---
# Managers & Receptionists

## Route

- `/team/managers/create/business` — create owner (profile 3).
- `/team/managers/create/manager` — create local admin (profile 4).
- `/team/managers/create/receptionist` — create receptionist (profile 7).
- `/team/managers/edit/business/:id`
- `/team/managers/edit/manager/:id`
- `/team/managers/edit/receptionist/:id`
- `/team/managers/view/:id` — detail (uses [[Barber View]] / `TeamViewTabs`).

## Functional

### Description
Unified create/edit flow for the administrative profiles (owner, local admin, receptionist), built on `TeamFormTabs` (the same component used by [[Barber Commission Form]] and [[Barber Rent Form]]). The profile is received via `state.profile` from [[Barbers List]].

### Sub-tabs (based on profile and locationId)
- **Profile 3 (Owner/Business)**: Profile → Permissions.
- **Profile 4 (Local Admin/Manager)**:
  - With locationId: Profile → Permissions.
  - Without locationId: Profile → Locations → Permissions.
- **Profile 7 (Receptionist)**:
  - With locationId: Profile → Permissions.
  - Without locationId: Profile → Locations → Permissions.

When the user agrees to also be a barber (dual profile), the `SelectBarberTypeScreen` tab (Commission/Rent) appears and from there the flow continues as [[Barber Commission Form]] or [[Barber Rent Form]].

### Flows
1. `profile` is read from `state.profile` (comes from [[Barbers List]]) and `id` from the URL.
2. The Profile tab uses `ManagerProfileFormScreen`.
3. The Permissions tab uses the matching screen:
   - profile 3 → `OwnerPermissionFormScreen`.
   - profile 4 → `ManagerPermissionFormScreen`.
   - profile 7 → `FrontDeskPermissionFormScreen`.
4. Final submit: `POST app/team` or `PUT app/team/:id`. Body:
   ```
   {
     team_form: profileForm,
     team_locations_form: locationForm,  // only if there is no locationId
     team_schedule_form: scheduleForm,
     team_permissions_form: permissionsForm
   }
   ```

**Alternative flows / edge cases**
- Dual profile: adds `team_permissions_barber_form` and other barber fields to the body.
- The "Save" button is hidden on the dual profile's intermediate screens until the last tab is reached.

### Roles with access
- Requires `app.permissions["team/managers"].includes("create")` or `update`.

### Sub-features / actions
- Define profile (name, email, phone, image, etc.).
- Assign locations (multi-location).
- Configure permissions per endpoint.
- Accept dual profile → add a barber layer.

---

## Technical

### Components
- `src/components/Migrar/screens/Team/TeamFormTabs.jsx` — shared orchestrator.
- `Managers/Form/ManagerProfileFormScreen.jsx` — profile form.
- `Managers/Form/OwnerPermissionFormScreen.jsx`, `ManagerPermissionFormScreen.jsx`, `FrontDeskPermissionFormScreen.jsx` — permission matrices per profile.
- `Managers/Form/SelectBarberTypeScreen.jsx` — dual profile selector.
- `Managers/Form/OwnerBarberPermissionFormScreen.jsx` — combined owner+barber permissions.
- `Users/Form/UserLocationFormScreen.jsx` — branch assignment.
- View: uses `TeamViewTabs` (see [[Barber View]]).

### State & contexts
See [[Barber Commission Form]] — they share `TeamFormTabs`.

### Endpoints consumed
| Verb | Route | When | Notes |
|-------|------|--------|-------|
| POST | `app/team` | Submit create | Body varies by profile and `locationId`. |
| PUT | `app/team/:id` | Submit update | Same. |

The sub-forms `GET` catalogs (`team/params`, `configuration/permissions`, locations, etc.).

### External dependencies
- `react-hook-form`, `react-i18next`.

### Implementation notes
- The routes use the "type" (`business|manager|receptionist`) as a visual/routing discriminator, but the numeric profile is passed via `state.profile`.
- Cross-links: [[Barbers List]], [[Barber Commission Form]], [[Barber Rent Form]], [[Barber View]].
