---
title: Categories Booking Lineup
tags: [barberlytics, frontend, services, feature]
updated: 2026-07-20
type: feature
---
# Categories Booking Lineup

## Route

`/services/categories/booking/lineup`

## Functional

### Description
Screen that allows reordering service categories and their inner services via drag & drop. This order is what the customer sees in the online booking flow.

### Flows
1. On entry, `GET services/categories` is loaded, returning categories with their nested services.
2. A `DragAndDropChildren` is rendered with categories as parent items and services as children.
3. The user drags to reorder categories and services within each category.
4. On Save, `PUT services/categories/booking_line_up` is sent with the updated array.
5. The X button opens a `CentralModal` to confirm cancellation.

**Alternative flows / edge cases**
- With no data it renders no items (silent).
- Services moved between categories: the UI accepts the operation (the child changes parent in the local state).

### Roles with access
- Requires `update` in `app.permissions["services/categories"]` to access it from the header of [[Services List]] ("Booking line up" action).

### Sub-features / actions
- Reorder categories (drag).
- Reorder services within a category (drag).
- Save / Cancel.

---

## Technical

### Components
- `src/components/Migrar/screens/Services/LineUp/BookingLineUpCategoriesScreen.jsx` — main screen.
- `src/components/atoms/LineUp/DragAndDropChildren.jsx` — hierarchical drag & drop.
- `src/components/atoms/CentralModal/CentralModal.jsx` — cancel confirmation.
- `src/components/atoms/Buttons/ButtonPrimary.jsx` / `ButtonOutline.jsx`.

### State & contexts
- `useState`: `data`, `optionsVisible`.
- Hooks: `useFetch` (`api.get`, `api.put`), `HandlerApp` (loader + toasts).

### Endpoints consumed
| Verb | Path | When | Notes |
|-------|------|--------|-------|
| GET | `services/categories` | On mount | Categories with nested services. |
| PUT | `services/categories/booking_line_up` | On save | Sends the full array. |

### External dependencies
- `react-i18next`, MUI (`Divider`).

### Implementation notes
- The component has a `TODO:AQUI VA UN NAVBAR` comment — the navbar inside the stepper is not yet implemented.
- The endpoint uses snake_case in the path (`booking_line_up`).
- This screen shares the concept with [[Services Lineup]] but operates at the category level.
- Cross-links: [[Services List]], [[Services Categories]], [[Services Lineup]].
