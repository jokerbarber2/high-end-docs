---
title: Customer Notifications
tags: [barberlytics, frontend, customers, feature]
updated: 2026-07-20
type: feature
---
# Customer Notifications

## Route

- `/notificaciones/customer/:id` — editing a customer's notification preferences.
- `/notificaciones/customer/create` — creation (uses the same `NotificacionesCustomer` component).
- `/notificaciones/customer/view/:id` — read-only view.

## Functional

### Description
Screen for configuring notification preferences for a customer. It allows enabling/disabling SMS and Email notifications for: reschedules, cancellations, availability suggestions, barber reminder, first customer reminder, second reminder, late arrival, missed appointment, and "ready barber".

### Flows
1. On entry (form), `GET /customer/show/notification/:id` is called and the checkboxes are filled in.
2. The user toggles checkboxes for SMS/Email and adjusts the minutes for reminders.
3. Submit — `POST /customers/add/notification` with `formData` that includes `customer_id`. On success, it reloads `/notificaciones/customer/:id` with `window.location.href`.
4. In the read-only view (`NotificacionesCustomerView`), all checkboxes are disabled; it shows `createdBy`, `createdAt`, `modifiedBy`, `modifiedAt`.

**Alternative flows / edge cases**
- The form has ~17 boolean flags (`customernotification_*`) + numeric fields for offsets.
- Some handlers (ready barber) are empty / hardcoded.
- Uses `window.location.href` instead of `useNavigate` — a full page reload.

### Roles with access
- Depends on configured permissions; there is no explicit filter in the component.

### Sub-features / actions
- Edit preferences per channel (email/sms).
- Configure reminder times (hours and minutes).

---

## Technical

### Components
- `src/components/pages/Customers/CustomerNotification/NotificacionesCustomer.jsx` — form (create/edit).
- `src/components/pages/Customers/CustomerNotification/NotificacionesCustomerView.jsx` — view.
- `src/components/pages/Customers/NavbarEdit.jsx`, `Navbar.jsx` — secondary customer navigation.
- `@mui/material` `Checkbox`, `TextField`.

### State & contexts
- `useState`: `data`, `title`, `filters`, `formData` (17+ boolean fields).
- `useFetch`, `HandlerApp`.
- `useParams` for `id`.
- Does not use `react-hook-form`.

### Endpoints consumed
| Verb | Route | When | Notes |
|-------|------|--------|-------|
| GET | `/customer/show/notification/:id` | On mount | Returns the current preference. |
| POST | `/customers/add/notification` | Create/update submit | Sends the entire `formData`. The backend detects whether to create or update. |

### External dependencies
- `@mui/material` `Checkbox`, `TextField`.

### Implementation notes
- The `handleCreate` and `handleUpdate` handlers are nearly identical (both `POST` to the same endpoint) — technical debt.
- Redirect with `window.location.href` instead of `nav()` — technical debt.
- The hours/minutes inputs share the same key (`usernotification_barber_reminder`) — bug: they overwrite each other.
- Cross-links: [[Customer View (Tabs)]].
