---
title: Barber Levels
tags: [barberlytics, frontend, team, feature]
updated: 2026-07-20
type: feature
---
# Barber Levels

## Route

- `/team/barber-level` — listing.
- `/team/barber-level/view/:id` — view (implemented as a modal).
- `/team/barber-level/create` — create (modal).
- `/team/barber-level/edit/:id` — edit (modal).

## Functional

### Description
CRUD of barber levels. Each level defines a commission percentage and groups a number of barbers. Levels are then used to calculate payments and prioritize assignments ([[Booking Lineup]] has a "Level" tab).

### Flows
1. `GET team/barber-level` → table with the level name, barber count, and commission formatted as a percentage.
2. Search by name, id, or commission.
3. "create" action → opens `BarberLevelsForm` as a controlled component (dialog `open/setOpen`).
4. "view" action → opens `BarberLevelsView` as a dialog.
5. "update" action → opens `BarberLevelsForm` passing `levelId`.
6. "delete" action → `DELETE team/barber-level/:id`.
7. "active/inactive" action → `PUT team/barber-level/:id` with `{action:'updateStatus', status}`.

**Alternative flows / edge cases**
- Although the routes `/team/barber-level/create` etc. exist, the real interaction happens through a modal from the listing.
- The "Levels" sub-tab in [[Barbers List]] uses `LevelsScreen`, which is different but shares the same purpose.

### Roles with access
- Requires `app.permissions["team/barber-level"]` with `view`/`create`/`update`/`delete`.

### Sub-features / actions
- Search.
- Create, edit, view, delete a level (all in a modal).
- Refresh.

---

## Technical

### Components
- `src/components/pages/BarberLevels/BarberLevels.jsx` — listing.
- `src/components/pages/BarberLevels/BarberLevelsForm.jsx` — create/edit modal.
- `src/components/pages/BarberLevels/BarberLevelsView.jsx` — view modal.
- `components/molecules/Header`.
- `react-data-table-component`.

### State & contexts
- `useState`: `data`, `permissions`, `menus`, `filters`, `open`, `openView`, `levelId`, `levelIdView`, `filterText`, `resetPaginationToggle`.
- `useContext(AppContext)` — `app.permissions[endpoint]`, `app.menus[parent]`.
- `useFetch`, `HandlerApp` (`formatPercent`, `actions2`, `tableRowEditProps`).

### Endpoints consumed
| Verb | Route | When | Notes |
|-------|------|--------|-------|
| GET | `team/barber-level` | On mount | List. |
| GET | `team/barber-level/:id` | View / Edit (modal) | Detail. |
| POST | `team/barber-level` | Submit create | — |
| PUT | `team/barber-level/:id` | Submit edit / status | — |
| DELETE | `team/barber-level/:id` | Delete | — |

### External dependencies
- `react-data-table-component`.

### Implementation notes
- There is also a `LevelsScreen` embedded in [[Barbers List]] (Levels tab) plus `ModalLevelForm`. Confirm whether this screen (`/team/barber-level`) is still navigated to directly or remained as a fallback.
- Cross-links: [[Barbers List]], [[Booking Lineup]].
