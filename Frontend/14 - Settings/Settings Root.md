# Settings Root

## Ruta

`/settings`

## Funcional

### Descripción
Menú maestro de configuración de la aplicación. Agrupa por bloques (Account setup, Team, Sales, Notifications, Client satisfaction) los enlaces a cada pantalla de settings. El contenido cambia según el `profile` del usuario:
- **Owner (1) y Admin (2)** ven todo excepto delete-account.
- **Manager (3) y Receptionist (4)** ven un subconjunto filtrado por `app.permissions` y ambos pueden borrar la cuenta.
- **Barbers (5, 6)** solo ven el selector de `Time Format` y el botón de borrar cuenta.

### Flujos
1. Usuario entra a `/settings` desde el menú lateral.
2. Se lee `app.profile` y `app.permissions` para decidir qué bloques renderizar.
3. Para barberos, se pide `GET /settings/timeformat/params` y `GET /settings/timeformat` para prellenar el select de formato horario.
4. Click en cualquier item → navega a la ruta hija (`/business-details/:id`, `/settings/billing-details`, etc.).
5. Click en "Delete Account" → abre `CentralModal` con confirmación textual (`delete account` / `eliminar cuenta`).

**Flujos alternativos / edge cases**
- El enlace de `Billing Details` para owner tiene un href buggy: `to="//settingssettings/billing-details"` (doble slash y doble prefijo). Deuda técnica.
- El bloque `Team` en la vista de owner duplica el enlace de `Commission` dos veces (bug visible).
- El link a `Notifications Center` solo aparece si `app.profile === 1 || 2 || 3` (para 4 no se muestra).
- El link a `Client Satisfaction` (`/client-satisfaction`) apunta a una ruta que **no existe** en `Router.jsx`.

### Roles con acceso
- **Owner** (profile 1) — sí, vista completa.
- **Admin** (profile 2) — sí, vista completa.
- **Manager** (profile 3) — sí, vista filtrada por permisos + delete-account.
- **Receptionist** (profile 4) — sí, vista muy reducida + delete-account.
- **Barber** (profile 5) — sí, solo TimeFormat + delete.
- **Barber (self-employed)** (profile 6) — sí, solo TimeFormat + delete.

### Sub-funcionalidades / acciones
- Navegar a cada sub-pantalla de settings.
- Cambiar formato horario (12h / 24h) y guardar con `PUT /settings/timeformat` (solo barberos).
- Abrir modal de delete-account con validación de texto de confirmación.
- Ejecutar `deleteMethod('unsuscribe-users/:userId')` cuando el texto es válido.

---

## Técnico

### Componentes
- `src/components/Migrar/screens/Settings/SettingsScreen.jsx` — pantalla principal.
- `src/components/atoms/CentralModal/CentralModal.jsx` — modal de confirmación de delete.
- `src/components/Migrar/componentes/Inputs/InputText/InputTextValidate.jsx` — input del texto de confirmación.
- `src/components/atoms/Buttons/ButtonPrimary` / `ButtonOutline`.

### Estado y contextos
- `AppContext` — `app.profile`, `app.company`, `app.locationId`, `app.permissions`.
- `useForm` (react-hook-form) para el input de confirmación.
- Estado local: `showDeleteModal`, `deleteConfirmationText`, `selectedValue` (formato horario), `timeFormat`.

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| GET   | `/settings/timeformat/params` | Al montar (solo profile > 4) | Devuelve opciones 12 / 24. |
| GET   | `/settings/timeformat` | Después de params | Valor actual del usuario. |
| PUT   | `/settings/timeformat` | Al guardar (barbero) | Actualiza `formatHour` en `AppContext`. |
| DELETE| `/unsuscribe-users/:userId` | Al confirmar delete-account | Envía `confirmation_text`. |

### Dependencias externas
- `react-i18next` para traducciones (ES/EN).
- `react-hook-form`, `react-router-dom` (`NavLink`).

### Notas de implementación
- Bugs conocidos:
  - `NavLink to="//settingssettings/billing-details"` en el bloque de Owner — no navega correctamente.
  - Duplicado del enlace `Commission` en el bloque Team del Owner.
  - Ruta `/client-satisfaction` no existe.
- La lógica de perfiles usa comparaciones sueltas (`app.profile === 1 || app.profile === 2`) sin constantes; propenso a errores.
- Enlaces cruzados: [[Delete Account]], [[Business Details]], [[Billing Details]], [[Payment Devices]], [[Online Booking]], [[Sales Taxes]], [[Sales Pricing]], [[Notifications Center]].
