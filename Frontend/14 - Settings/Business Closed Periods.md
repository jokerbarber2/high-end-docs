---
title: Business Closed Periods
tags: [barberlytics, frontend, settings, feature]
updated: 2026-07-20
type: feature
---
# Business Closed Periods

## Route

`/business-closed`

## Functional

### Description
Management of periods in which the location is closed (vacations, uncovered holidays, closures for remodeling, etc.). These ranges block the creation of bookings in the calendar for those dates.

### Flows
1. The user goes to `/business-closed` from `SettingsScreen > Business Closed`.
2. `GET closed-periods` returns the listing.
3. They are shown in `CardEditAndDelete` with `start_date - end_date`, description, and location.
4. Click "Add new" → `RightModal2` with `BodyClosedPeriodsModal` (form for dates + description + location).
5. Save → `reloadData` callback that re-runs `sendRequest`.
6. Edit → same modal with the selected item's `id`.
7. Delete → `CentralModal` confirmation → `DELETE closed-periods/:id`.

**Alternative flows / edge cases**
- No periods: shows `EmptyState` with the `closedPeriods` image.
- The `showResult` state prevents showing the empty state before the response is received.

### Roles with access
- **Owner** (profile 1) — yes.
- **Admin** (profile 2) — yes.
- **Manager** (profile 3) — if they have `app.permissions["closed-periods"]?.includes("view")`.
- **Receptionist / Barbers** — not in the menu.

### Sub-features / actions
- Add, edit, delete periods.

---

## Technical

### Components
- `src/components/pages/BusinessClosedPeriods/BusinessClosedPeriodsScreen.jsx`.
- `src/components/atoms/RightModal/BodyClosedPeriods/BodyClosedPeriodsModal.jsx`.
- `src/components/atoms/Cards/CardEditAndDelete.jsx`.
- `CentralModal`, `RightModal2`.

### State & contexts
- Local state: `data`, `selectedItem`, `openModalEdit`, `openModalDelete`, `showResult`.
- `HandlerApp.formatDateShort` to display dates.

### Endpoints consumed
| Verb | Path | When | Notes |
|-------|------|--------|-------|
| GET   | `closed-periods` | On mount | — |
| DELETE| `closed-periods/:id` | On confirming delete | — |
| (POST/PUT inside `BodyClosedPeriodsModal`) | — | On save | — |

### External dependencies
- `react-i18next`, `react-router-dom`.

### Implementation notes
- The card has `navigate="customers"` as a prop but it is not actually used (the card does not navigate on click).
- Cross-links: [[Settings Root]], `Calendar & Appointments`.
