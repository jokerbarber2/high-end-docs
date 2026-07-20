# Team Permission

## Ruta

`/team-permission`

## Funcional

### Descripción
Configuración de permisos por rol (barbero comisión, barbero renta, recepción, admin de sucursal, owner). Se organiza en tabs y cada tab presenta una matriz de checkboxes por módulo → acción (view/create/update/delete). Cada rol tiene su propia pantalla.

### Flujos
1. Owner o Admin entra a `/team-permission`.
2. Se renderizan tabs según `app.profile`:
   - Si `app.profile === 3` (Owner): 5 tabs (Admin, Comisión, Renta, Recepción, Owner).
   - Si no: 3 tabs (Comisión, Renta, Recepción).
3. Cada sub-screen carga sus permisos vía `GET` propio (patrón `PermissionScreen*`).
4. El usuario marca/desmarca checkboxes. `setHasChange(true)` habilita el guardado.
5. Click en "Save" del footer global → `setSendForm(randomNumber())` que dispara el submit del sub-screen activo.
6. Cada sub-screen escucha `sendForm` y hace `POST` con su matriz.

**Flujos alternativos / edge cases**
- Si no hay cambios, el botón save no dispara nada.
- El tab activo se pasa por URL param `:screen` (si viene).

### Roles con acceso
- **Owner** (profile 3 según lógica) — sí, todos los tabs.
- **Admin** (profile 2) — sí, tabs limitados.
- **Manager** — según `app.permissions["settings/permissions/company"]?.includes("update")`.
- **Receptionist / Barbers** — no.

### Sub-funcionalidades / acciones
- Toggle permisos por módulo por rol.
- Guardar cambios (footer global).

---

## Técnico

### Componentes
- `src/components/Migrar/screens/Settings/PermissionsForm/PermissionsFormTabs.jsx` — contenedor con tabs.
- `PermissionScreenAdmin.jsx`, `PermissionScreenCommission.jsx`, `PermissionScreenRent.jsx`, `PermissionScreenReception.jsx`, `PermissionScreenOwner.jsx`.
- `PermissionsForm/dict.js` — diccionario de módulos/acciones.
- `TabsNavigationsList`, `HeaderViewScreen`.

### Estado y contextos
- `AppContext` — `app.profile`.
- `useParams` — `id`, `screen`.
- Estado local: `sendForm`, `hasChange`.

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| GET   | `settings/permissions/...` | On mount de cada sub-screen | El endpoint exacto varía por rol. |
| POST  | `settings/permissions/...` | Al guardar | Envía la matriz completa. |

### Dependencias externas
- `react-i18next`, `react-router-dom` `useParams`.

### Notas de implementación
- El patrón de "submit remoto" (`sendForm` como random number, `hasChange` como flag) es propio del proyecto.
- Enlaces cruzados: [[Settings Root]], módulo `08 - Team`.
