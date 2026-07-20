---
title: Barber Rent Form
tags: [barberlytics, frontend, team, feature]
updated: 2026-07-20
type: feature
---
# Barber Rent Form

## Route

- `/team/barbers/create/rent`
- `/team/barbers/edit/rent/:id`

## Functional

### Description
Multi-step wizard (the same `TeamFormTabs` component as [[Barber Commission Form]]) to create/edit a barber who works on rent (profile 6). Payments are modeled as a fixed/monthly rent instead of per-service commission, and that is the main functional difference versus commission.

### Sub-tabs
- **With location**:
  1. Profile
  2. Services
  3. Payments (rent)
  4. Schedule
  5. Permissions
  6. Options
- **Without location**:
  1. Profile
  2. Locations
  3. Payments
  4. Schedule
  5. Permissions
  6. Options

### Flows
Identical to [[Barber Commission Form]]. Key difference: step 3's sub-form uses `BarberRentPaymentsFormScreen` instead of `BarberCommissionCompensationForm`, and the permissions sub-form uses `BarberRentPermissionFormScreen` (not `BarberCommissionPermissionFormScreen`).

**Alternative flows / edge cases**
- Mode detection via `location.pathname.includes('rent')` to rename the tab "Compensation" → "Payments".
- Also supports dual profile (see [[Barber Commission Form]]).

### Roles with access
- Requires `app.permissions["team/barbers"].includes("create")` or `update`.

### Sub-features / actions
See [[Barber Commission Form]].

---

## Technical

### Components
- `src/components/Migrar/screens/Team/TeamFormTabs.jsx` — same orchestrator; case `profile === 6`.
- `Barbers/Forms/BarberRentPaymentsFormScreen.jsx` — rent configuration.
- `Barbers/Forms/BarberRentPermissionFormScreen.jsx` — permissions.
- The remaining sub-forms are shared with commission.

### State & contexts
See [[Barber Commission Form]].

### Endpoints consumed
| Verb | Route | When | Notes |
|-------|------|--------|-------|
| POST | `app/team` | Submit create | `team_form`, `team_services_form`/`team_locations_form`, `team_payment_form`, `team_schedule_form`, `team_permissions_barber_form`, `team_option_form`. |
| PUT | `app/team/:id` | Submit update | Same. |

### External dependencies
See [[Barber Commission Form]].

### Implementation notes
- Profile 6 corresponds to the "self-employed" model in many parts of the code (for example in `CustomersViewTabs` to preload the barber for the calendar context).
- Cross-links: [[Barber Commission Form]], [[Barber View]], [[Barbers List]].
