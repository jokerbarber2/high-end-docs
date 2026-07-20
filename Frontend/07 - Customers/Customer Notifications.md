# Customer Notifications

## Rutas

- `/notificaciones/customer/:id` — edición de preferencias de notificaciones de un cliente.
- `/notificaciones/customer/create` — creación (usa mismo componente `NotificacionesCustomer`).
- `/notificaciones/customer/view/:id` — vista de solo lectura.

## Funcional

### Descripción
Pantalla de configuración de preferencias de notificaciones para un cliente. Permite habilitar/deshabilitar notificaciones por SMS y Email para: reprogramaciones, cancelaciones, sugerencias de disponibilidad, recordatorio para el barbero, primer recordatorio al cliente, segundo recordatorio, llegada tarde, cita perdida y "ready barber".

### Flujos
1. Al entrar (form) se llama `GET /customer/show/notification/:id` y se rellenan los checkboxes.
2. Usuario toggle-a checkboxes por SMS/Email y ajusta minutos para recordatorios.
3. Submit — `POST /customers/add/notification` con `formData` que incluye `customer_id`. Al éxito recarga `/notificaciones/customer/:id` con `window.location.href`.
4. En la vista de solo lectura (`NotificacionesCustomerView`) todos los checkboxes están deshabilitados; muestra `createdBy`, `createdAt`, `modifiedBy`, `modifiedAt`.

**Flujos alternativos / edge cases**
- El formulario tiene ~17 flags booleanos (`customernotification_*`) + campos numéricos para offsets.
- Algunos handlers (ready barber) están vacíos / hardcoded.
- Usa `window.location.href` en vez de `useNavigate` — recarga completa.

### Roles con acceso
- Depende de permisos configurados; no hay filtro explícito en el componente.

### Sub-funcionalidades / acciones
- Editar preferencias por canal (email/sms).
- Configurar tiempos de recordatorio (horas y minutos).

---

## Técnico

### Componentes
- `src/components/pages/Customers/CustomerNotification/NotificacionesCustomer.jsx` — form (crear/editar).
- `src/components/pages/Customers/CustomerNotification/NotificacionesCustomerView.jsx` — vista.
- `src/components/pages/Customers/NavbarEdit.jsx`, `Navbar.jsx` — navegación secundaria del cliente.
- `@mui/material` `Checkbox`, `TextField`.

### Estado y contextos
- `useState`: `data`, `title`, `filters`, `formData` (17+ campos booleanos).
- `useFetch`, `HandlerApp`.
- `useParams` para `id`.
- No usa `react-hook-form`.

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| GET | `/customer/show/notification/:id` | On mount | Devuelve la preferencia actual. |
| POST | `/customers/add/notification` | Submit create/update | Envía todo el `formData`. El backend detecta si crea o actualiza. |

### Dependencias externas
- `@mui/material` `Checkbox`, `TextField`.

### Notas de implementación
- Los handlers `handleCreate` y `handleUpdate` son casi idénticos (ambos `POST` al mismo endpoint) — deuda técnica.
- Redirect con `window.location.href` en vez de `nav()` — deuda técnica.
- Los inputs de horas/minutos comparten la misma clave (`usernotification_barber_reminder`) — bug: sobreescriben.
- Enlaces cruzados: [[Customer View (Tabs)]].
