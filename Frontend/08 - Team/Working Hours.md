---
title: Working Hours
tags: [barberlytics, frontend, team, feature]
updated: 2026-07-20
type: feature
---
# Working Hours

## Route

`/team/workinghours` — declared in the Router but the element is empty (`element: ""`). In practice it is accessed as a sub-tab inside [[Barbers List]] (tab `team.workingHour`).

## Functional

### Description
View of the team's weekly schedule (shifts) per location. It shows a grid-style table with each barber as a row and each day of the week as a column, with the shifts (start–end time) per cell. It allows editing and deleting shifts via modals.

### Flows
1. On mount, `GET team/schedule?startDate={today}` → gets the current week's shifts and `startDayOfWeek` (configured in settings).
2. The week's start date is computed based on `startDayOfWeek` and the business timezone.
3. When navigating to another week (changing `startDate`), a new `GET team/schedule?startDate={date}` is made.
4. The location selector filters the result locally.
5. Actions per shift:
   - **Edit** (`handleEditShiftModal`) → RightModal with start/end time inputs using `react-hook-form`.
   - **Delete** (`handleDeleteShiftModal`) → confirmation CentralModal.
6. Empty: `EmptyState` with an image.

**Alternative flows / edge cases**
- Language: `moment.locale(i18n.language)` for the day labels.
- Validation: if `endTime <= startTime`, `schedulemodified_end` is cleared.
- Blocks and vacations were planned as actions (`blockShift`, `vacationsShift`) — commented out.

### Roles with access
- Requires `app.permissions["team/schedule"]` — not explicitly filtered in the current component (assumes access from [[Barbers List]]).

### Sub-features / actions
- View week (navigation).
- Filter by location.
- Edit shift.
- Delete shift.

---

## Technical

### Components
- `src/components/Migrar/screens/Team/WorkingHours/WorkingHoursView.jsx` — screen.
- `src/components/Migrar/screens/Team/WorkingHours/WorkingHoursView.css` — styles.
- `react-data-table-component` `DataTable`.
- `atoms/RightModal/RightModal2` (edit) and `atoms/CentralModal/CentralModal` (delete).
- `Inputs/InputSelect`, `InputSelectNoValidated`.
- `atoms/Buttons/ButtonPrimary`, `ButtonOutline`, `ButtonPrimaryInline`.
- `Migrar/componentes/emptyState/EmptyState`.
- `moment-timezone` with the ES locale.

### State & contexts
- `useState`: `locations`, `selectedLocation`, `locale`, `data`, `filterData`, `startDate`, `startDateStr`, `tableColumns`, `modalVisible`, `deleteModalVisible`, `editModalBarber`, `startOfWeek`, `deleteTarget`, `showResult`.
- `useContext(AppContext)` — `app.timezone`, `app.locations`, `app.locationId`.
- `react-hook-form` for editing.
- `useFetch`, `HandlerApp`.

### Endpoints consumed
| Verb | Route | When | Notes |
|-------|------|--------|-------|
| GET | `team/schedule?startDate={date}` | Mount / week change / location change | Returns `data` and `startDayOfWeek`. |
| PUT/DELETE | (depends on action) | Edit/delete shift | Implemented in handlers not shown here. |

### External dependencies
- `moment-timezone`.
- `react-data-table-component`.
- `react-hook-form`.
- `react-i18next`.

### Implementation notes
- The `/team/workinghours` route is registered in the Router but with no component (`element: ""`) — likely a placeholder. The component lives as a tab.
- It is designed to work per selected location; without `app.locationId` it may show all of them.
- Cross-links: [[Barbers List]].
