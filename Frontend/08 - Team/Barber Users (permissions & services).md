---
title: Barber Users (permissions & services)
tags: [barberlytics, frontend, team, feature]
updated: 2026-07-20
type: feature
---
# Barber Users (permissions & services)

## Route

- `/team/usersbarber/view/:id` — simple barber view (classic profile).
- `/team/usersbarber/permissions/:id` — permissions matrix per endpoint.
- `/team/usersbarber/services/:id` — assignment of the services they perform.

## Functional

### Description
A set of classic screens for a barber (predating the migration to `TeamViewTabs`). They are still used to: show the profile, configure permissions per endpoint (view/update/create/delete/inactive matrix), and assign the services they can perform along with price, duration, and fee.

### Sub-screens
1. **View** (`BarbersView`) — read-only profile with name, level, payment type, phone, areas of interest, email, customer type, and a "Scheduling visibility" toggle.
2. **Permissions** (`BarbersPermissionsForms`) — huge matrix with a checkbox per endpoint (companies, calendar, booking, customer, customer/notes, customer/reputation, and more). The body uses the endpoint key as a property of the formData object.
3. **Services** (`TeamServicesScreen`) — list of the business's services with an activation checkbox, price, new-customer price, duration, and fee.

### Flows
- **View**: `GET team/usersbarber/:id` → fills read-only TextFields.
- **Permissions**: `GET configuration/permissions/:id` (inferred from the declared endpoint) → formData → checkboxes.
- **Services**: `GET services/services-barber/:id?action=getAllBarberForServices` → list with checkboxes; allows saving the active ones per barber.

**Alternative flows / edge cases**
- The "areas of interest" in `BarbersView` are hardcoded (Haircut, Beard, Color…) — TODO: connect to real data.
- `BarbersView` has no submit; it is read-only.
- The "Actions" dropdown items in the header are empty (`#` links).

### Roles with access
- Requires permissions configured per specific endpoint.

### Sub-features / actions
- View barber profile.
- Toggle "Select all" in services.
- Edit permissions per endpoint.

---

## Technical

### Components
- `src/components/pages/Barbers (users)/BarbersView.jsx` — profile view.
- `src/components/pages/Team/BarbersPermissionsForms.jsx` — permissions matrix.
- `src/components/pages/Barbers (users)/TeamServicesScreen.jsx` — service assignment.
- `src/components/pages/Barbers (users)/NavbarBarbers.jsx`, `NavbarEditBarbers.jsx` — navigation between the 3 sub-screens.
- `Migrar/screens/Services/ServicesLocations/CardSimpleWithImageServices` — card per service.
- `atoms/Inputs/SwitchObject`.
- `@mui/material` `TextField`, `Checkbox`, `FormControlLabel`.

### State & contexts
- Local `useState` in each screen.
- `useContext(AppContext)` — permissions.
- `useFetch`, `HandlerApp`.

### Endpoints consumed
| Verb | Route | When | Notes |
|-------|------|--------|-------|
| GET | `team/usersbarber/:id` | View | Profile. |
| GET | `configuration/permissions/:id` | Permissions | Matrix per endpoint. |
| GET | `services/services-barber/:id?action=getAllBarberForServices` | Services | Service list with per-barber state. |
| POST/PUT | (depends on screen) | Submit | Save changes. |

### External dependencies
- `react-hook-form` in `TeamServicesScreen`.
- `@mui/material`.

### Implementation notes
- These screens are legacy (pre `TeamViewTabs`) — likely candidates for migration/deprecation.
- The permissions matrix literally declares every system endpoint as keys; consider generating them dynamically from the backend.
- Cross-links: [[Barber View]], [[Users]].
