---
title: Service Combos
tags: [barberlytics, frontend, services, feature]
updated: 2026-07-20
type: feature
---
# Service Combos

## Route

`/services/combo/create` — creation
`/services/combo/edit/:id` — editing
`/services/combo/view/:id` — display
Listing inside the "Combos" tab of [[Services List]].

## Functional

### Description
Combos are services composed of several sub-services (e.g., haircut + beard). They share the same `services` table on the backend with `service_combo = 1`. The UI mostly reuses the same tabs and components as [[Service Form]] / [[Service View]] but changes the General tab to a combo-specific one.

### Flows
1. **Create combo** (`/services/combo/create`): tabs change based on location:
   - No location: **General (combo)** → **Locations**.
   - With location: **General (combo)** → **Team** → **Advanced (combo)**.
2. In the combo's General tab, the services that make it up and their order are selected.
3. On save it sends `POST app/service` (the backend distinguishes via a combo flag) or `PUT app/service/:id`.
4. **Display** (`/services/combo/view/:id`): same tabs (`ServicesComboGeneralView`, `ServicesViewTeam`, `ServicesComboAdvanceView` or `ServicesViewLocations`).
5. Delete confirms with `CentralModal` and calls `DELETE services/:id`.
6. Redirects to `/services` with `state.screen = 2` (Combos tab).

**Alternative flows / edge cases**
- The Team tab is shared with regular services (`ServicesTeamForm` / `ServicesViewTeam`), since barber assignment uses the same model.
- The Locations tab is also reused (`ServicesLocationForm` / `ServicesViewLocations`).

### Roles with access
Same as services: `create`/`update`/`delete` in `app.permissions["services"]`.

### Sub-features / actions
- General combo: name, category, price, duration, image, selection of the services that make up the combo.
- Advanced combo: resources and additional configuration.
- Team: enabled barbers.
- Locations (business): locations where the combo is available.

---

## Technical

### Components
- `src/components/Migrar/screens/Services/ServicesCombo/ServiceComboForms/ServicesComboFormsTabs.jsx` — form container.
- `src/components/Migrar/screens/Services/ServicesCombo/ServiceComboForms/ServicesComboGeneralForm.jsx` — General combo tab.
- `src/components/Migrar/screens/Services/ServicesCombo/ServiceComboForms/ServicesComboAdvanceForm.jsx` — Advanced combo tab.
- `src/components/Migrar/screens/Services/ServicesCombo/ServiceComboViews/ServicesComboViewTabs.jsx` — view container.
- `src/components/Migrar/screens/Services/ServicesCombo/ServiceComboViews/ServicesComboGeneralView.jsx` — general view.
- `src/components/Migrar/screens/Services/ServicesCombo/ServiceComboViews/ServicesComboAdvanceView.jsx` — advanced view.
- Reuses `ServicesTeamForm`, `ServicesLocationForm`, `ServicesViewTeam`, `ServicesViewLocations`.
- `ServiceComboStyles.css` — specific styles.
- `ServicesCombo.jsx` (inside `ServicesList/`) — listing table.

### State & contexts
Identical to that of `ServicesFormsTabs`: `index`, `maxIndex`, `sendForm`, `sendData`, `generalForm`, `locationForm`, `teamForm`, `advanceForm`, `serviceId`, `serviceLocationId`.

### Endpoints consumed
| Verb | Path | When | Notes |
|-------|------|--------|-------|
| GET | `services-combo?service_combo=1` | List combos | In `ServicesCombo.jsx`. |
| GET | `services/:id` | View combo | Brings info and `servicelocation_id`. |
| POST | `app/service` | Create combo | Body same as a service but with combo data. |
| PUT | `app/service/:id` | Edit combo | Same. |
| DELETE | `services/:id` | Delete combo | — |
| PUT | `services-combo/:id` | Toggle active/inactive | Body `{action:'updateStatus', status}`. |

### External dependencies
- `react-hook-form`, `react-i18next`, `react-data-table-component`.

### Implementation notes
- The combos listing uses the `services-combo` endpoint with `service_combo=1` but the delete points to `services/:id`. This is intentional: the backend shares the table.
- There is a `ServicesComboFormsTabs_eliminar.jsx` in the repo, apparently an old file — a cleanup candidate (technical debt).
- Cross-links: [[Services List]], [[Service Form]], [[Service View]], [[Services Lineup]].
