---
title: Barber Commission Form
tags: [barberlytics, frontend, team, feature]
updated: 2026-07-20
type: feature
---
# Barber Commission Form

## Route

- `/team/barbers/create/commission`
- `/team/barbers/edit/commission/:id`

## Functional

### Description
Multi-step wizard (`TeamFormTabs`) to create/edit a barber who works on commission (profile 5). It saves the profile, the services they perform, the compensation scheme (commission), schedule, permissions, and additional options. It supports *dual profile* mode when the user is also an owner/admin/receptionist with a barber profile.

### Sub-tabs (based on `app.locationId`)
- **With location** (`app.locationId !== ""`):
  1. Profile
  2. Services
  3. Compensation
  4. Schedule
  5. Permissions
  6. Options
- **Without location** (multi-location):
  1. Profile
  2. Locations (branch assignment)
  3. Compensation
  4. Schedule
  5. Permissions
  6. Options

### Flows
1. On first arrival, `state.profile === 5`.
2. Each tab renders a controlled form; it sends data to the parent via `setDataForm`.
3. On Continue: `setSendForm(random)` triggers the current tab's internal submit, the child validates and advances `index`.
4. On the last tab, the Save button → `setSendData(true)` → `handleSubmitForm()` (POST) or `handleUpdateForm()` (PUT).
5. Body built by `buildBodyRequest`:
   - `team_form`, `team_services_form` (with loc), `team_locations_form` (without loc), `team_payment_form`, `team_schedule_form`, `team_permissions_barber_form`, `team_option_form`.
6. On success → navigates to `/team/barbers` with `state: {screen: 0}`.

**Alternative flows / edge cases (dual profile)**
- If the user agrees to also be a manager/receptionist (`acceptDualProfile`), the flow adds tabs for the second profile and `SelectBarberTypeScreen` selects commission or rent.
- The header switches to `HeaderCreateDualProfile` with a 2-step stepper.

### Roles with access
- Requires `app.permissions["team/barbers"].includes("create")` or `update`.

### Sub-features / actions
- Tab navigation (`TabsNavigationForm`).
- Cancel with confirmation (`HeaderEditScreen`).
- Independent sub-forms.

---

## Technical

### Components
- `src/components/Migrar/screens/Team/TeamFormTabs.jsx` — orchestrator.
- `Barbers/Forms/BarberProfileFormScreen.jsx` — profile.
- `Barbers/Forms/BarbersServicesFormScreen.jsx` — services (with locationId).
- `Users/Form/UserLocationFormScreen.jsx` — locations (without locationId).
- `Barbers/Forms/BarberCommissionCompensationForm.jsx` — commission.
- `Users/Form/UserSheduleFormScreen.jsx` — schedule.
- `Barbers/Forms/BarberCommissionPermissionFormScreen.jsx` — permissions.
- `Barbers/Forms/BarberOptionsFormScreen.jsx` — options.
- `Managers/Form/SelectBarberTypeScreen.jsx` — dual profile selector.
- `Barbers/Forms/BarberOwnerProfileFormScreen.jsx` — owner-barber profile (dual).
- `HeaderCreateDualProfile.jsx` — header with stepper (dual).
- `atoms/Tabs/TabsNavigationForm` — tabs with progress.
- `Migrar/HeaderScreen/HeaderEditScreen`.

### State & contexts
- `useState`: `profile`, `actions`, `screens`, `index`, `maxIndex`, `maxIndexForm`, `sendForm`, `sendData`, `dualProfile*`, `barberType`, `managerProfile`, plus objects for each sub-form (`profileForm`, `compensationForm`, `scheduleForm`, `permissionsForm`, `servicesForm`, `optionsForm`, `locationForm`, `permissionsBarberForm`).
- `useContext(AppContext)` — `app.profile`, `app.locationId`.
- `useLocation` for `state.profile`, `state.screen`.
- `useParams` — `id`.

### Endpoints consumed
| Verb | Route | When | Notes |
|-------|------|--------|-------|
| POST | `app/team` | Submit create | Composite body based on the flow. |
| PUT | `app/team/:id` | Submit update | Same structure. |

Each sub-form calls its own endpoints for catalogs (services, levels, countries, etc.) and `GET`s details when editing.

### External dependencies
- `react-hook-form` in each sub-form.
- `react-i18next`.

### Implementation notes
- The `TeamFormTabs` component is over 1500 lines — it uses a switch on `profile` and `dualProfile` to pick the set of screens and actions. Consider refactoring.
- The "compensation" tab name changes to "payments" if the URL contains `rent` (`location.pathname.includes('rent')`).
- Cross-links: [[Barber Rent Form]], [[Managers & Receptionists]], [[Barber View]], [[Barbers List]].
