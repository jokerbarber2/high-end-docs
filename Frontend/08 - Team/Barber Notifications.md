---
title: Barber Notifications
tags: [barberlytics, frontend, team, feature]
updated: 2026-07-20
type: feature
---
# Barber Notifications

## Route

- `/notificaciones/barbers/:id` — edit preferences.
- `/notificaciones/barbers/create` — create (same `NotificacionesBarbers` component).
- `/notificaciones/barbers/view/:id` — read-only view.

## Functional

### Description
Configuration of the barber's notification preferences (by Email, SMS, and Push): reschedules, cancellations, barber reminder (with an offset in hours), first customer reminder, second reminder, arrival, missed appointment, stock (inventory), and walkin.

### Flows
1. On mount, `GET /team/usersnotifications/:id` is called.
2. `handleDependencies` filters the response against `formData` (which declares the expected keys: `usernotification_*`) and populates it.
3. The user toggles checkboxes per channel and adjusts offsets.
4. Submit: `PUT /team/usersnotifications/:id` (update) or `POST` for create (based on a flag).
5. On success → reloads with `window.location.href = '/notificaciones/barbers/:id'`.

**Alternative flows / edge cases**
- The view screen (`NotificacionesBarberView`) shows the checkboxes disabled and audit data (createdBy, createdAt, modifiedBy, modifiedAt).
- Push notifications appear as flags (`_push`) — their full wiring is still pending.

### Roles with access
- Depends on the permissions configured per endpoint; launched from the barber view.

### Sub-features / actions
- Toggle per channel (email/sms/push) per event type.
- Configure offsets in hours.

---

## Technical

### Components
- `src/components/pages/Barbers (users)/NotificacionesBarbers.jsx` — form.
- `src/components/pages/Barbers (users)/NotificacionesBarberView.jsx` — view.
- `src/components/pages/Barbers (users)/NavbarBarbers.jsx`, `NavbarEditBarbers.jsx` — secondary nav.
- `@mui/material` `Checkbox`, `TextField`.

### State & contexts
- `useState`: `data`, `title`, `formData` (~30 boolean flags + offsets).
- `useFetch`, `HandlerApp`.
- `useParams` — `id`, `user_id`.

### Endpoints consumed
| Verb | Route | When | Notes |
|-------|------|--------|-------|
| GET | `/team/usersnotifications/:id` | On mount | Current barber preferences. |
| PUT | `/team/usersnotifications/:id` | Submit update | Updates formData. |

### External dependencies
- `@mui/material`.

### Implementation notes
- Uses `window.location.href` to reload instead of `useNavigate` — technical debt.
- Very similar in structure to [[Customer Notifications]] but with more flags (includes push, stock, and walkin).
- Cross-links: [[Barber View]], [[Barber Users (permissions & services)]], [[Customer Notifications]].
