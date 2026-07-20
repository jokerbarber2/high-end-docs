# Notifications Center

## Ruta

`/notifications-center`

## Funcional

### Descripción
Centro de configuración de notificaciones (push y email) de la plataforma. Se organiza en sub-tabs por perfil de usuario/receptor y permite activar o desactivar cada evento individualmente. Aplica al Owner y a la administración de la locación; el resto de perfiles no llegan a esta pantalla desde el menú de settings.

### Flujos
1. Owner o Admin entra a `/settings` y hace click en "Notifications center".
2. Se abre la pantalla con seis pestañas horizontales (`TabsNavigationsList`), una por cada rol destinatario.
3. Cada tab carga desde `notifications/center/<uuid>` los switches correspondientes (push y/o email).
4. El usuario cambia los switches → al guardar (botón del formulario interno) se hace un `POST` a `notifications/center` con el objeto de flags.
5. La pantalla no tiene footer global de guardar: cada sub-tab persiste su propio formulario.

**Flujos alternativos / edge cases**
- Si no existe un registro previo, el backend devuelve valores por defecto (`1` para push, casi todos activos; `0` para varios reportes por email).
- Los IDs de sección (`12327fec-…`) están cableados en cada sub-screen; no se resuelven dinámicamente en frontend.

### Sub-tabs
1. `NotificationsAdminScreen` — Admin de sucursal (`t("notificationCenter.localAdmin")`).
2. `NotificationsComissionScreen` — Barbero por comisión.
3. `NotificationsRentScreen` — Barbero por renta.
4. `NotificationsFrontDeskScreen` — Recepcionista / Front desk.
5. `NotificationsOwnerScreen` — Dueño (reportes diarios, semanales, mensuales, KPIs, importaciones, retención, ocupación, etc.).
6. `NotificationsCustomerScreen` — Notificaciones que reciben los clientes (recordatorio de cita, promociones, encuestas).

### Roles con acceso
- **Owner** (profile 1) — sí. Enlace visible en `SettingsScreen`.
- **Admin** (profile 2) — sí.
- **Manager** (profile 3) — sí (solo si `app.profile === 3` según `SettingsScreen`).
- **Receptionist** (profile 4) — no (no aparece el bloque en su vista de settings).
- **Barber / Barber self-employed** (profile 5, 6) — no.

### Sub-funcionalidades / acciones
- Toggle push/email por evento (usa `InputSwitch`).
- Algunos campos numéricos como `notification_occupation_percentage`, `notification_barber_retention_percentage` para definir umbrales.
- Cambio de tab conserva el estado interno de cada formulario (React lo mantiene mientras no se desmonta el árbol).

---

## Técnico

### Componentes
- `src/components/Migrar/screens/Settings/Notifications/NotificationsCenterTabs.jsx` — contenedor principal con `HeaderViewScreen` + `TabsNavigationsList`.
- `src/components/Migrar/screens/Settings/Notifications/NotificationsAdminScreen.jsx`
- `src/components/Migrar/screens/Settings/Notifications/NotificationsComissionScreen.jsx`
- `src/components/Migrar/screens/Settings/Notifications/NotificationsRentScreen.jsx`
- `src/components/Migrar/screens/Settings/Notifications/NotificationsFrontDeskScreen.jsx`
- `src/components/Migrar/screens/Settings/Notifications/NotificationsOwnerScreen.jsx`
- `src/components/Migrar/screens/Settings/Notifications/NotificationsCustomerScreen.jsx`
- `src/components/atoms/Tabs/TabsNavigationsList.jsx` — navegador de tabs.

### Estado y contextos
- `useForm` (react-hook-form) por cada sub-screen.
- No consume `AppContext` directamente en el `Tabs`, pero cada sub-screen usa `HandlerApp` y `useFetch` que sí leen del contexto (token, company, locationId).

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| GET   | `notifications/center/<section_uuid>` | On mount de cada sub-screen | El UUID (`12327fec-…`) está hardcoded por tipo de destinatario. |
| POST  | `notifications/center` | Al guardar el formulario de cada sub-screen | Envía los flags `notification_*_push` / `notification_*_email`. |

### Dependencias externas
- `react-i18next` para labels.
- `firebase/messaging` para recibir push en runtime (no en esta pantalla, sino en `MainHeader` → ver [[In-app Notifications]]).

### Notas de implementación
- Sección incompleta de UI: hay muchos flags definidos en el estado por defecto que no tienen switch visible; el backend igual los recibe con el valor default.
- Los UUIDs hardcoded son deuda técnica; si el backend cambia estos IDs, la pantalla deja de funcionar.
- Enlaces cruzados: [[In-app Notifications]], [[Firebase]], [[Settings Root]].
