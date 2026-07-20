# In-app Notifications

## Ruta

`interno` — no es una pantalla, es un dropdown modal montado desde `MainHeader` (organism global).

## Funcional

### Descripción
Sistema de notificaciones en tiempo real para el dashboard del owner/admin. Recibe notificaciones push desde Firebase Cloud Messaging y las combina con el historial persistente que devuelve el backend. El usuario ve una campanita con contador; al hacer click abre un modal lateral con la lista filtrable por All / Unread.

### Flujos
1. Al montar `MainHeader`, se ejecuta:
   - `onMessage(messaging, callback)` — escucha mensajes push en foreground.
   - `GET notifications/dashboard/<user>/user?type=0` — historial persistente.
2. Cuando llega un push nuevo, se actualiza el contador y (si el modal está abierto) la lista.
3. Usuario abre modal:
   - `NavbarFilter` con opciones `All` y `Unread` (filtra `notificationdashboard_status`).
   - `ListNotifications` renderiza cada `notificationdashboard_*` con título, descripción (ES/EN según localStorage), fecha y estado.
4. Click en una notificación:
   - Si `status === "READ"` → navega a la ruta (`notificationdashboard_accion`).
   - Si `status !== "READ"` → `PUT notifications/dashboard/:id/status` con `{notificationdashboard_status: "READ"}`, luego dispara reload.

**Flujos alternativos / edge cases**
- Sin notificaciones: `EmptyState` "notes".
- El componente `NotificationsDashModal` recibe `notifications` como prop desde el header (ya cargadas).
- El VAPID key para FCM está hardcoded en `FirebaseUtil.generateToken`.

### Roles con acceso
- Todos los usuarios autenticados que reciban notificaciones dirigidas.

### Sub-funcionalidades / acciones
- Filtrar All / Unread.
- Marcar como leída al clickear.
- Navegar a la ruta destino de la notificación.

---

## Técnico

### Componentes
- `src/components/Migrar/screens/Notifications_Dash/NotificationsDashModal.jsx` — modal con lista.
- `src/components/organisms/MainHeader.jsx` — monta el modal, escucha Firebase, carga historial.
- `src/components/atoms/SimpleList/ListNotifications/ListNotifications` — item de la lista.
- `src/components/Migrar/componentes/filter/NavbarFilter` — filtro.
- `src/components/Migrar/componentes/emptyState/EmptyState`.

### Estado y contextos
- Estado local (en el modal): `data`, `dataFiltered`, `showResult`.
- `MainHeader` mantiene `notifications`, `isReloadNotification`.

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| GET   | `notifications/dashboard/<user>/user?type=0` | On mount de `MainHeader` y al `isReloadNotification` cambiar | Devuelve el histórico. |
| PUT   | `notifications/dashboard/:id/status` | Al abrir una no-leída | Marca como READ. |

### Dependencias externas
- **Firebase Messaging** (`firebase/messaging`) — `onMessage`, `getToken` con VAPID key.
- `src/firebase/config-firebase.jsx` exporta `messaging`.
- `public/firebase-messaging-sw.js` — service worker de FCM.
- `public/notification-sound.mp3` — sonido opcional.
- `react-i18next`, `react-router-dom`.

### Notas de implementación
- El VAPID key vive hardcoded en `src/utils/FirebaseUtil.jsx`; considerar moverlo a `env-local`.
- El token FCM se envía al backend en el login para asociarlo al usuario.
- Enlaces cruzados: [[Firebase]], [[Notifications Center]], [[SMS & OTP]].
