---
title: Service View
tags: [barberlytics, frontend, services, feature]
updated: 2026-07-20
type: feature
---
# Service View

## Route

`/services/view/:id`

## Functional

### Description
Detail of an individual service with tabs per section. Like the form, the structure changes depending on whether a location is selected.

### Flows
1. The service data is loaded (`GET services/:id`) for the General tab.
2. The tabs are shown:
   - No location (business admin, profile 3): **General** and **Locations**.
   - With location: **General**, **Team**, **Advanced**.
3. `HeaderViewScreen` shows actions: Update (navigates to edit) and Delete (modal + `DELETE services/:id`).
4. The "Back" button returns to `/services` on the Services tab (`state.screen = 1`).
5. Tab change via URL: `?tab=n` or the `:screen` param.

**Alternative flows / edge cases**
- Delete removes it and navigates back to the listing.
- Navigation between tabs updates `serviceLocationId`, which then feeds Team and Advanced.

### Roles with access
- Requires `view` on `services`. Update/Delete require `update`/`delete`.

### Sub-features / actions
- General tab (`ServicesView`): image, name, category, price, duration, description, visibility.
- Team tab (`ServicesViewTeam`): assigned barbers.
- Advanced tab (`ServicesViewAdvance`): resources, buffer time, add-ons.
- Locations tab (`ServicesViewLocations`): active locations.
- Delete service.

---

## Technical

### Components
- `src/components/Migrar/screens/Services/ServicesView/ServicesViewTabs.jsx` — tabs container.
- `src/components/Migrar/screens/Services/ServicesView/ServicesView.jsx` — General tab.
- `src/components/Migrar/screens/Services/ServicesView/ServicesViewTeam.jsx` — Team tab.
- `src/components/Migrar/screens/Services/ServicesView/ServicesViewAdvance.jsx` — Advanced tab.
- `src/components/Migrar/screens/Services/ServicesView/ServicesViewLocations.jsx` — Locations tab.
- `src/components/Migrar/HeaderScreen/HeaderViewScreen.jsx` — header with back + actions.
- `src/components/atoms/Tabs/TabsNavigationsList.jsx` — tabs.
- `src/components/atoms/CentralModal/CentralModal.jsx` — delete confirmation.

### State & contexts
- `useState`: `options`, `actions`, `activeTab`, `openModal`, `serviceLocationId`.
- `useContext(AppContext)` — `app.permissions`, `app.profile`, `app.locationId`.
- `useParams` (`id`, `screen`), `useSearchParams` (`tab`).
- Hooks: `useFetch`, `HandlerApp`.

### Endpoints consumed
| Verb | Path | When | Notes |
|-------|------|--------|-------|
| GET | `services/:id` | On mount | Brings `service_*` and `servicelocation_id`. |
| DELETE | `services/:id` | Confirm delete | Redirects to `/services` (screen 1). |

### External dependencies
- `react-i18next`, MUI.

### Implementation notes
- `ServicesView` propagates `servicelocation_id` to the parent so the following tabs (Team, Advanced) can make their parameterized requests.
- Business admin without a location uses profile == 3 and sees the Locations tab instead of Team/Advanced.
- Cross-links: [[Services List]], [[Service Form]], [[Service Combos]].
