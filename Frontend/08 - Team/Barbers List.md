---
title: Barbers List
tags: [barberlytics, frontend, team, feature]
updated: 2026-07-20
type: feature
---
# Barbers List

## Route

`/team/barbers`

## Functional

### Description
Main screen of the Team module. It presents the team with sub-tab navigation. From here you launch the member-creation flows (commission barber, rent barber, super admin, local admin, receptionist), manage levels, review schedules, and access the lineups.

### Sub-tabs
1. **Barbers** (`BarberScreen`) — barber listing.
2. **Levels** (`LevelsScreen`) — configured levels. Can be reloaded via `reloadLevels`.
3. **Working Hours** (`WorkingHoursView`) — weekly schedule (see [[Working Hours]]).
4. **Managers** (`ManagersScreen`) — only visible if `team/managers` includes `view`.

### Flows
1. On entry, the action options are computed based on permissions:
   - Create member (opens `RightModal` with `SimpleCardSelectable` per profile).
   - Create level (opens `ModalLevelForm`).
   - Booking Line Up (navigates to `/team/booking/lineup`).
   - Walk-in / Online Line Up (navigates to `/team/barbers/lineup`).
   - Active team (navigates to `/team/activate`, requires `locationId`).
2. The member-creation modal presents the options allowed by `app.profile`:
   - profile 3 (superAdmin) — visible if `app.profile <= 3`.
   - profile 4 (localAdmin) — visible if `app.profile <= 4`.
   - profile 7 (receptionist) — visible if `app.profile <= 4 || app.profile === 7`.
   - profile 5 (barber commission) and profile 6 (barber rent) — visible if `app.profile <= 8`.
3. On confirm, it navigates to `/team/managers/create/{business|manager|receptionist}` or `/team/barbers/create/{commission|rent}` depending on the selection.
4. The level modal (`ModalLevelForm`) allows creating a quick level. When finished, if the current tab is "1" (Levels) it reloads; otherwise it navigates to `/team/barbers?tab=1`.

**Alternative flows / edge cases**
- Without `locationId`, access to lineups and activate is not allowed.
- The tabs are generated dynamically based on `app.permissions["team/managers"]`.

### Roles with access
Depends on `app.permissions["team/barbers"]`, `team/managers`, `team/levels`, `team/barbers/lineup`, `team/barbers/lineup/walkin-online`.
- **Owner / Local Admin / Manager** — full access.
- **Receptionist** — partial (based on permissions).
- **Barber commission / rent** — can see the listing if they have `view`.

### Sub-features / actions
- Switch sub-tab (Barbers, Levels, Working Hours, Managers).
- Create member (RightModal with profiles).
- Create level (`ModalLevelForm`).
- Navigate to lineups and activate.

---

## Technical

### Components
- `src/components/Migrar/screens/Team/TeamListTabs.jsx` — orchestrator.
- `Barbers/List/BarberScreen.jsx`, `Level/List/LevelsScreen.jsx`, `WorkingHours/WorkingHoursView.jsx`, `Managers/List/ManagersScreen.jsx` — sub-tabs.
- `TeamForms/ModalLevelForm.jsx` — level-creation modal.
- `Migrar/componentes/simpleCardSelectable/SimpleCardSelectable` — selectable cards in the modal.
- `atoms/Tabs/TabsNavigationsList` — tabs.
- `Migrar/HeaderScreen/HeaderScreen` — header + actions.
- `atoms/RightModal/RightModal` — creation modal (code note: use this modal, not `RightModal2`).

### State & contexts
- `useState`: `options`, `actions`, `teamOptions`, `selectedProfile`, `optionsVisible`, `modalLevel`, `reloadLevels`.
- `useContext(AppContext)` — `app.permissions`, `app.profile`, `app.locationId`.
- `useLocation` → reads `state.screen` for the initial tab.
- `useSearchParams` — `tab` parameter for reloading Levels.

### Endpoints consumed
No direct calls; each sub-tab consumes its own.

### External dependencies
- `react-router-dom` (`useNavigate`, `useLocation`, `useSearchParams`).
- `react-i18next`.

### Implementation notes
- Author: Johan Reyes, modified by Paula Melo (2025-01-15).
- Member creation goes through [[Barber Commission Form]] / [[Barber Rent Form]] / [[Managers & Receptionists]] with `state: {profile}` in the navigation.
- Cross-links: [[Barber Commission Form]], [[Barber Rent Form]], [[Managers & Receptionists]], [[Barber Levels]], [[Working Hours]], [[Barbers Lineup]], [[Booking Lineup]], [[Team Activate]].
