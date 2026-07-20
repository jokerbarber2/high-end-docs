---
title: Payment Devices
tags: [barberlytics, frontend, settings, feature]
updated: 2026-07-20
type: feature
---
# Payment Devices

## Route

`/devices`

## Functional

### Description
Registration and management of physical POS devices (card terminals) associated with a location. It is used when the location operates with a physical terminal that communicates with Barberlytics via TPN + auth key.

### Flows
1. The user goes to `/devices` (appears in `SettingsScreen` only if `app.locationId !== ""`).
2. `GET devices/pos` returns the location's devices.
3. They are listed in `CardEditAndDelete` with name + serial + location.
4. Click "Add new" or a card's "Edit" button → `RightModal2` with a form:
   - `devicepos_name` (visible name).
   - `devicepos_sn` (serial number).
   - `devicepos_tpn` (Terminal Product Number, numeric input).
   - `devicepos_authkey` (terminal auth key).
5. Save → `POST devices/pos` (create) or `PUT devices/pos/:id` (update). `location_id: app.locationId` is injected.
6. Delete → `CentralModal` → `DELETE devices/pos/:id`.

**Alternative flows / edge cases**
- No devices: `EmptyState` with the `device` image and a CTA.
- The modal uses `useEffect` to prefill fields when `selectedItem` changes.
- The success message on delete says `closedPeriods.delete` (i18n key copy/paste bug).

### Roles with access
- **Owner / Admin / Manager** — if they have a location selected.
- **Barbers** — no.

### Sub-features / actions
- Add / Edit / Delete a device.

---

## Technical

### Components
- `src/components/Migrar/screens/Settings/PaymentDevicesScreen.jsx`.
- `src/components/Migrar/componentes/Inputs/InputNumber/InputNumber`.
- `RightModal2`, `CentralModal`, `CardEditAndDelete`, `EmptyState`.

### State & contexts
- `AppContext` — `app.locationId` (triggers the `sendRequest`).
- `useForm` (react-hook-form).
- Local state: `data`, `selectedItem`, `openModalEdit`, `openModalDelete`, `showResult`.

### Endpoints consumed
| Verb | Path | When | Notes |
|-------|------|--------|-------|
| GET   | `devices/pos` | On mount and when `locationId` changes | — |
| POST  | `devices/pos` | Create | Injects `location_id`. |
| PUT   | `devices/pos/:id` | Update | Injects `location_id`. |
| DELETE| `devices/pos/:id` | Delete | — |

### External dependencies
- `react-hook-form`, `react-i18next`.

### Implementation notes
- The i18n key for the delete message is wrong (`closedPeriods.delete` instead of one belonging to the devices module).
- Cross-links: [[Settings Root]], [[Payment Integration]], [[Payment Gateways]].
