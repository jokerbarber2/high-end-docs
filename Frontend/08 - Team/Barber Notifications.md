# Barber Notifications

## Rutas

- `/notificaciones/barbers/:id` — edición de preferencias.
- `/notificaciones/barbers/create` — creación (mismo componente `NotificacionesBarbers`).
- `/notificaciones/barbers/view/:id` — vista de solo lectura.

## Funcional

### Descripción
Configuración de preferencias de notificaciones del barbero (por Email, SMS y Push): reprogramaciones, cancelaciones, recordatorio para el barbero (con offset en horas), primer recordatorio al cliente, segundo recordatorio, arrival, missed appointment, stock (inventario) y walkin.

### Flujos
1. On mount se llama `GET /team/usersnotifications/:id`.
2. `handleDependencies` filtra el response contra el `formData` (que declara las claves esperadas: `usernotification_*`) y se rellena.
3. Usuario toggle-a checkboxes por canal y ajusta offsets.
4. Submit: `PUT /team/usersnotifications/:id` (update) o `POST` para create (según flag).
5. Éxito → recarga con `window.location.href = '/notificaciones/barbers/:id'`.

**Flujos alternativos / edge cases**
- La pantalla de vista (`NotificacionesBarberView`) muestra los checkboxes deshabilitados y datos de auditoría (createdBy, createdAt, modifiedBy, modifiedAt).
- Push notifications aparecen como flags (`_push`) — pendiente su conexión completa.

### Roles con acceso
- Depende de permisos configurados por endpoint; se lanza desde la vista de barbero.

### Sub-funcionalidades / acciones
- Toggle por canal (email/sms/push) por tipo de evento.
- Configurar offsets en horas.

---

## Técnico

### Componentes
- `src/components/pages/Barbers (users)/NotificacionesBarbers.jsx` — form.
- `src/components/pages/Barbers (users)/NotificacionesBarberView.jsx` — vista.
- `src/components/pages/Barbers (users)/NavbarBarbers.jsx`, `NavbarEditBarbers.jsx` — nav secundaria.
- `@mui/material` `Checkbox`, `TextField`.

### Estado y contextos
- `useState`: `data`, `title`, `formData` (~30 flags booleanos + offsets).
- `useFetch`, `HandlerApp`.
- `useParams` — `id`, `user_id`.

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| GET | `/team/usersnotifications/:id` | On mount | Preferencias actuales del barbero. |
| PUT | `/team/usersnotifications/:id` | Submit update | Actualiza formData. |

### Dependencias externas
- `@mui/material`.

### Notas de implementación
- Usa `window.location.href` para recargar en vez de `useNavigate` — deuda técnica.
- Muy similar en estructura a [[Customer Notifications]] pero con más flags (incluye push, stock y walkin).
- Enlaces cruzados: [[Barber View]], [[Barber Users (permissions & services)]], [[Customer Notifications]].
