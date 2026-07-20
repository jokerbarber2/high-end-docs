---
title: Barber View
tags: [barberlytics, frontend, team, feature]
updated: 2026-07-20
type: feature
---
# Barber View

## Route

- `/team/barbers/view/:type/:id` — commission/rent barber detail.
- `/team/managers/view/:id` — uses the same component for managers/owner/receptionist.

## Functional

### Description
Detail screen with tab navigation for any team member. It adjusts tabs and actions based on `profile` (owner 3, admin 4, barber commission 5, barber rent 6, receptionist 7) and `app.locationId`. Header with actions: edit, block/unblock, delete (only if `user_principal !== 1`).

### Sub-tabs
Computed dynamically:

**With `locationId`:**
- Profile 5 (barber commission): Profile, Services, Compensation, Schedule, Permissions, Options.
- Profile 6 (barber rent): Profile, Services, Payments, Schedule, Permissions, Options.
- Profile 3 / 4 / 7: Profile, Permissions.

**Without `locationId`:**
- Profile 5: Profile, Locations, Compensation, Schedule, Permissions, Options.
- Profile 6: Profile, Locations, Payments, Schedule, Permissions, Options.
- Profile 3: Profile, Permissions (Owner).
- Profile 4/7: Profile, Locations, Permissions.

### Flows
1. `profile` is read from `location.state`.
2. Initial tab from `?tab=` in the query string.
3. Header actions based on permissions and profile:
   - Edit → navigates to `/team/barbers/edit/:type/:id` or `/team/managers/edit/business/:id`.
   - Block/Unlock → `PUT team/barbers/:id/{inactive|active}` or `team/managers/*` with `{profile_id, userbarber_active|user_active}`.
   - Delete → `PUT team/barbers/delele-users/:id` or `team/managers/delete-users/:id` with `{profile_id}`.
4. Header texts (block/edit/delete) are translated by profile via a `useEffect` that sets `blockTitle`, `editTitle`, `deleteTitle`.

**Alternative flows / edge cases**
- `user_principal === 1` hides the delete action.
- Changing state (block/unlock) keeps the same screen and only refreshes `isActive`.

### Roles with access
Requires permissions based on profile:
- barber (5/6): `team/barbers` `update`/`delete`.
- manager (3/4/7): `team/managers` `update`/`delete`.

### Sub-features / actions
- Switch tab.
- Edit.
- Block/unblock.
- Delete.

---

## Technical

### Components
- `src/components/Migrar/screens/Team/TeamViewTabs.jsx` — orchestrator.
- `Barbers/View/BarberProfileViewScreen.jsx`, `BarberServicesViewScreen.jsx`, `BarberCommissionCompensationView.jsx`, `BarberPaymentsViewScreen.jsx`, `BarberOptionsViewScreen.jsx`, `BarberRentPermissionsViewScreen.jsx`, `BarberCommissionPermissionsViewScreen.jsx`.
- `Users/View/UsersLocationViewScreen.jsx`, `UsersScheduleViewScreen.jsx`.
- `Managers/View/ManagersViewProfileScreen.jsx`, `OwnerPermissionViewScreen.jsx`, `ManagerPermissionViewScreen.jsx`, `FrontDeskPermissionViewScreen.jsx`.
- `Migrar/HeaderScreen/HeaderViewScreen`, `atoms/Tabs/TabsNavigationsList`.

### State & contexts
- `useState`: `blockTitle`, `editTitle`, `deleteTitle`, `actions`, `options`, `isActive`, `activeTab`, `userPrincipal`.
- `useContext(AppContext)` — permissions, profile, locationId.
- `useParams`: `id`, `type`, `screen`.
- `useLocation`: `state.profile`, `state.isActive`.
- `useSearchParams`: `tab`.
- `useFetch`, `HandlerApp`.

### Endpoints consumed
| Verb | Route | When | Notes |
|-------|------|--------|-------|
| PUT | `team/barbers/:id/inactive` / `team/managers/:id/inactive` | Block | Body `{profile_id, [field]:0}`. |
| PUT | `team/barbers/:id/active` / `team/managers/:id/active` | Unlock | Body `{profile_id, [field]:1}`. |
| PUT | `team/barbers/delele-users/:id` / `team/managers/delete-users/:id` | Delete | Body `{profile_id}`. The route has the typo "delele". |

Each sub-tab makes its own `GET team/usersbarber/:id` or equivalents.

### External dependencies
- `react-router-dom`.

### Implementation notes
- Author: Johan Reyes, 2024-12-30.
- The delete endpoint has the typo `delele-users` — keep it to avoid breaking.
- `userPrincipalData` is a callback that a child tab (`BarberProfileViewScreen`, `ManagersViewProfileScreen`) invokes to report whether the user is principal (`user_principal`), which changes the visibility of "delete".
- Cross-links: [[Barbers List]], [[Barber Commission Form]], [[Barber Rent Form]], [[Managers & Receptionists]].
