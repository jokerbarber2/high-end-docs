---
title: Services Lineup
tags: [barberlytics, frontend, services, feature]
updated: 2026-07-20
type: feature
---
# Services Lineup

## Route

`/services/lineup` — services line up (booking).
`/services/lineup/combo` — combos line up per location.

## Functional

### Description
Screen that lets an administrator order how categories and services/combos appear in the customer booking flow. There are two views: the general one (`services/lineup`) focused on categories + services of the current location, and the combos one (`services/lineup/combo`) that only orders the location's combos.

### Flows
**`/services/lineup` (`ServicesBookingLineUpTabs`)**
1. Redirects to `/services` if there is no `app.locationId`.
2. Shows a single "Categories" tab with `CategoriesLineUpScreen`.
3. `CategoriesLineUpScreen` loads `GET services/categories/line_up` (if there is no cached `dataForm`) and presents a `DragAndDropChildren`.
4. On Save it sends `POST services/categories/booking_line_up` with the array and redirects to `/services`.

**`/services/lineup/combo` (`ServicesComboLineUp`)**
1. Requires `app.locationId`. If there is none, it shows an alert and does not load data.
2. Loads `GET services/lineup/combo/:locationId`.
3. Shows a `DragAndDrop` (flat) with the combos.
4. Save sends `PUT services/lineup/combo/:locationId` with the ordered list and redirects to `/services/lineup/combo`.

**Alternative flows / edge cases**
- Navigation between the two views is hardcoded in `ServicesComboLineUp` via `NavLink` to `/services/lineup` and `/services/lineup/combo`.
- Cancel navigates to `/services`.

### Roles with access
- Requires `update` in category/service-related permissions and a selected location.

### Sub-features / actions
- Reorder categories with nested services (general line up).
- Reorder combos per location.
- Cancel / Save.

---

## Technical

### Components
- `src/components/Migrar/screens/Services/LineUp/ServicesBookingLineUpTabs.jsx` — tabs container for `/services/lineup`.
- `src/components/Migrar/screens/Services/LineUp/CategoriesLineUpScreen.jsx` — categories subtab with drag & drop.
- `src/components/Migrar/screens/Services/LineUp/ServicesComboLineUp.jsx` — view dedicated to combos.
- `src/components/Migrar/screens/Services/LineUp/ServicesLineUp.jsx` — alternative variant (appears to be legacy).
- `src/components/atoms/LineUp/DragAndDropChildren.jsx` — hierarchical drag & drop.
- `src/utils/DragAndDrop.jsx` — flat drag & drop (used by combos).
- `src/components/Migrar/HeaderScreen/HeaderEditScreen.jsx` — header + cancel modal.

### State & contexts
- `useState`: `index`, `categoriesForm`, `data`.
- `useContext(AppContext)` — `app.locationId`.
- Hooks: `useFetch`, `HandlerApp`.

### Endpoints consumed
| Verb | Path | When | Notes |
|-------|------|--------|-------|
| GET | `services/categories/line_up` | On mount categories tab | Categories with nested services. |
| POST | `services/categories/booking_line_up` | Save categories | Sends the updated array. |
| GET | `services/lineup/combo/:locationId` | On mount combos view | Returns the location's combos. |
| PUT | `services/lineup/combo/:locationId` | Save combos | — |

### External dependencies
- `react-i18next`.

### Implementation notes
- There is some duplication with [[Categories Booking Lineup]] (`/services/categories/booking/lineup`), which consumes similar endpoints (`services/categories` GET + `services/categories/booking_line_up` PUT). `ServicesBookingLineUpTabs` is the newer wizard-style version; the other follows an old model.
- `ServicesComboLineUp` has a `NavLink` to `#` for categories (technical debt), suggesting the unified flow is still being built.
- Cross-links: [[Services List]], [[Services Categories]], [[Categories Booking Lineup]], [[Service Combos]].
