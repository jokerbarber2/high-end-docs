---
title: Booking Lineup
tags: [barberlytics, frontend, team, feature]
updated: 2026-07-20
type: feature
---
# Booking Lineup

## Route

`/team/booking/lineup`

## Functional

### Description
Configuration of the order in which online appointments (booking) are assigned. It offers two ordering criteria: by **barber** (manual order among barbers) and by **level** (uses the levels defined in [[Barber Levels]] to prioritize).

### Sub-tabs
1. **Barber** (`TeamLineUpFormScreen`) — order by individual barber.
2. **Level** (`LevelLineUpFormScreen`) — order by level.

### Flows
1. Requires `app.locationId`; without it, it redirects to `/team/barbers`.
2. Each tab loads its list, allows reordering, and saves the state in `teamForm` or `levelForm`.
3. On Save → `POST team/booking/lineup`:
   ```
   {
     team_form: teamForm,
     level_form: levelForm
   }
   ```
4. On success → navigates to `/team/barbers` (screen 0).

**Alternative flows / edge cases**
- Cancel triggers a modal.
- Conceptually linked to [[Barber Levels]].

### Roles with access
- Requires `app.permissions["team/barbers/lineup"]` with `view`/`update`.

### Sub-features / actions
- Reorder (implemented in each sub-form).
- Switch tab (Barber ↔ Level).
- Save both criteria in a single request.

---

## Technical

### Components
- `src/components/Migrar/screens/Team/LineUp/Booking/BookingLineUpTabs.jsx` — orchestrator.
- `TeamLineUpFormScreen.jsx`, `LevelLineUpFormScreen.jsx` — sub-forms.
- `Migrar/HeaderScreen/HeaderEditScreen`.

### State & contexts
- `useState`: `index`, `teamForm`, `levelForm`.
- `useContext(AppContext)` — `app.locationId`.
- `useFetch`, `HandlerApp`.

### Endpoints consumed
| Verb | Route | When | Notes |
|-------|------|--------|-------|
| POST | `team/booking/lineup` | Submit | Body `{team_form, level_form}`. |

### External dependencies
- `react-router-dom`.
- `react-i18next`.

### Implementation notes
- Structure very similar to [[Barbers Lineup]] but with different criteria (level vs walk-in/online).
- Cross-links: [[Barbers Lineup]], [[Barber Levels]], [[Barbers List]].
