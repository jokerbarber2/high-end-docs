---
title: In-app Notifications
tags: [barberlytics, frontend, profile-notifications, feature]
updated: 2026-07-20
type: feature
---
# In-app Notifications

## Route

`internal` — not a screen; it is a dropdown modal mounted from `MainHeader` (global organism).

## Functional

### Description
Real-time notification system for the owner/admin dashboard. It receives push notifications from Firebase Cloud Messaging and combines them with the persistent history the backend returns. The user sees a bell with a counter; clicking it opens a side modal with the list filterable by All / Unread.

### Flows
1. When `MainHeader` mounts, the following run:
   - `onMessage(messaging, callback)` — listens for foreground push messages.
   - `GET notifications/dashboard/<user>/user?type=0` — persistent history.
2. When a new push arrives, the counter is updated and (if the modal is open) the list too.
3. The user opens the modal:
   - `NavbarFilter` with `All` and `Unread` options (filters `notificationdashboard_status`).
   - `ListNotifications` renders each `notificationdashboard_*` with title, description (ES/EN based on localStorage), date, and status.
4. Click on a notification:
   - If `status === "READ"` → navigates to the route (`notificationdashboard_accion`).
   - If `status !== "READ"` → `PUT notifications/dashboard/:id/status` with `{notificationdashboard_status: "READ"}`, then triggers a reload.

**Alternative flows / edge cases**
- No notifications: `EmptyState` "notes".
- The `NotificationsDashModal` component receives `notifications` as a prop from the header (already loaded).
- The VAPID key for FCM is hardcoded in `FirebaseUtil.generateToken`.

### Roles with access
- All authenticated users who receive targeted notifications.

### Sub-features / actions
- Filter All / Unread.
- Mark as read on click.
- Navigate to the notification's target route.

---

## Technical

### Components
- `src/components/Migrar/screens/Notifications_Dash/NotificationsDashModal.jsx` — modal with the list.
- `src/components/organisms/MainHeader.jsx` — mounts the modal, listens to Firebase, loads history.
- `src/components/atoms/SimpleList/ListNotifications/ListNotifications` — list item.
- `src/components/Migrar/componentes/filter/NavbarFilter` — filter.
- `src/components/Migrar/componentes/emptyState/EmptyState`.

### State & contexts
- Local state (in the modal): `data`, `dataFiltered`, `showResult`.
- `MainHeader` maintains `notifications`, `isReloadNotification`.

### Endpoints consumed
| Verb | Path | When | Notes |
|-------|------|--------|-------|
| GET   | `notifications/dashboard/<user>/user?type=0` | On mount of `MainHeader` and when `isReloadNotification` changes | Returns the history. |
| PUT   | `notifications/dashboard/:id/status` | On opening an unread one | Marks as READ. |

### External dependencies
- **Firebase Messaging** (`firebase/messaging`) — `onMessage`, `getToken` with a VAPID key.
- `src/firebase/config-firebase.jsx` exports `messaging`.
- `public/firebase-messaging-sw.js` — FCM service worker.
- `public/notification-sound.mp3` — optional sound.
- `react-i18next`, `react-router-dom`.

### Implementation notes
- The VAPID key lives hardcoded in `src/utils/FirebaseUtil.jsx`; consider moving it to `env-local`.
- The FCM token is sent to the backend at login to associate it with the user.
- Cross-links: [[Firebase]], [[Notifications Center]], [[SMS & OTP]].
