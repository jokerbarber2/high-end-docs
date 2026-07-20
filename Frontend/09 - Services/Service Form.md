---
title: Service Form
tags: [barberlytics, frontend, services, feature]
updated: 2026-07-20
type: feature
---
# Service Form

## Route

`/services/create` — creation
`/services/edit/:id` — editing

## Functional

### Description
Wizard/tabs to create or edit an individual service. The tab structure changes depending on whether a location is selected: with no location (business admin) it shows **General → Locations**; with a location it shows **General → Team → Advanced**.

### Flows
1. `HeaderEditScreen` is rendered with a cancel option (confirmation modal).
2. The user fills out the General tab (name, description, category, price, duration, image, color, visibility, taxes).
3. In business mode (no `locationId`), **Locations** follows: select which locations it will be available in.
4. In local admin mode (with `locationId`), **Team** follows (enabled barbers) and then **Advanced** (resources, buffer time, add-ons, restrictions).
5. The bottom button acts as "Continue" if it is not the last tab and as "Save" on the last one. In edit mode it always says "Save" and sends everything with the `SEND|<random>` prefix.
6. On save: `POST app/service` (create) or `PUT app/service/:id` (edit). Redirects to `/services` with `state.screen = 1`.

**Alternative flows / edge cases**
- The request body is assembled based on `app.locationId` and `app.profile`:
  - With locationId: `{services_form, services_team_form, services_advance_form}`.
  - Business admin (empty locationId, profile 1-3): `{services_form, services_location_form}`.
- Dynamic screen change if the user switches location mid-creation (`useEffect` effect).
- `maxIndex` controls the furthest tab reached so the user can go back without losing data.

### Roles with access
- Requires `create` or `update` in `app.permissions["services"]`.
- **Owner/Admin/Manager** — yes.
- **Barber** — normally no.

### Sub-features / actions
- General tab: base service data.
- Locations tab (no location): multi-location assignment with per-location price/duration.
- Team tab (with location): barbers who offer the service.
- Advanced tab: resources, add-ons, buffer time.
- Cancel button with confirmation modal.

---

## Technical

### Components
- `src/components/Migrar/screens/Services/ServicesForm/ServicesFormsTabs.jsx` — tabs container + general submit.
- `src/components/Migrar/screens/Services/ServicesForm/ServicesForm.jsx` — General tab.
- `src/components/Migrar/screens/Services/ServicesForm/ServicesLocationForm.jsx` — Locations tab.
- `src/components/Migrar/screens/Services/ServicesForm/ServicesTeamForm.jsx` — Team tab.
- `src/components/Migrar/screens/Services/ServicesForm/ServicesAdvancedForm.jsx` — Advanced tab.
- `src/components/Migrar/screens/Services/ServicesForm/InternServiceBarber.jsx` / `InternTeamServiceBarber.jsx` — internal sub-selectors.
- `src/components/Migrar/HeaderScreen/HeaderEditScreen.jsx` — header with cancel.
- `src/components/atoms/Tabs/TabsNavigationForm.jsx` — wizard-style navigation.

### State & contexts
- `useState`: `index`, `maxIndex`, `maxIndexForm`, `sendForm`, `sendData`, `serviceId`, `serviceLocationId`, `generalForm`, `locationForm`, `teamForm`, `advanceForm`, `actions`, `screens`.
- `useContext(AppContext)` — `app.locationId`, `app.profile`.
- `useMemo` (`actionCalculate`) recomputes the tab structure when the profile or location changes.
- `react-hook-form` (inside each subform) for validations.

### Endpoints consumed
| Verb | Path | When | Notes |
|-------|------|--------|-------|
| POST | `app/service` | Create | Body with `services_form` + the corresponding tabs. |
| PUT | `app/service/:id` | Edit | Same. |

### External dependencies
- `react-hook-form`, `react-i18next`, MUI.

### Implementation notes
- The `sendForm = "SEND|" + random` pattern in edit mode forces all subforms to be submitted at once regardless of the active tab.
- `setServiceLocationId` propagates from `ServicesForm` up to the parent so that Team/Advanced know which `servicelocation_id` to reference.
- Cross-links: [[Services List]], [[Service View]], [[Service Combos]].
