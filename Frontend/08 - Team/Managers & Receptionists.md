# Managers & Receptionists

## Rutas

- `/team/managers/create/business` — crear owner (profile 3).
- `/team/managers/create/manager` — crear local admin (profile 4).
- `/team/managers/create/receptionist` — crear receptionist (profile 7).
- `/team/managers/edit/business/:id`
- `/team/managers/edit/manager/:id`
- `/team/managers/edit/receptionist/:id`
- `/team/managers/view/:id` — detalle (usa [[Barber View]] / `TeamViewTabs`).

## Funcional

### Descripción
Flujo unificado de creación/edición para los perfiles administrativos (owner, local admin, receptionist), montado sobre `TeamFormTabs` (el mismo componente usado por [[Barber Commission Form]] y [[Barber Rent Form]]). El profile se recibe por `state.profile` desde [[Barbers List]].

### Sub-tabs (según profile y locationId)
- **Profile 3 (Owner/Business)**: Profile → Permissions.
- **Profile 4 (Local Admin/Manager)**:
  - Con locationId: Profile → Permissions.
  - Sin locationId: Profile → Locations → Permissions.
- **Profile 7 (Receptionist)**:
  - Con locationId: Profile → Permissions.
  - Sin locationId: Profile → Locations → Permissions.

Cuando el usuario acepta ser también barbero (dual profile), aparece el tab `SelectBarberTypeScreen` (Commission/Rent) y a partir de ahí el flujo continúa como [[Barber Commission Form]] o [[Barber Rent Form]].

### Flujos
1. Se lee `profile` desde `state.profile` (viene de [[Barbers List]]) y `id` de la URL.
2. Tab Profile usa `ManagerProfileFormScreen`.
3. Tab Permissions usa el screen correspondiente:
   - profile 3 → `OwnerPermissionFormScreen`.
   - profile 4 → `ManagerPermissionFormScreen`.
   - profile 7 → `FrontDeskPermissionFormScreen`.
4. Submit final: `POST app/team` o `PUT app/team/:id`. Body:
   ```
   {
     team_form: profileForm,
     team_locations_form: locationForm,  // solo si no hay locationId
     team_schedule_form: scheduleForm,
     team_permissions_form: permissionsForm
   }
   ```

**Flujos alternativos / edge cases**
- Dual profile: agrega `team_permissions_barber_form` y otros campos de barbero al body.
- El botón "Save" está oculto en pantallas intermedias del dual profile hasta llegar al último tab.

### Roles con acceso
- Requiere `app.permissions["team/managers"].includes("create")` o `update`.

### Sub-funcionalidades / acciones
- Definir perfil (nombre, email, teléfono, imagen, etc.).
- Asignar locations (multi-ubicación).
- Configurar permisos por endpoint.
- Aceptar dual profile → añadir capa de barbero.

---

## Técnico

### Componentes
- `src/components/Migrar/screens/Team/TeamFormTabs.jsx` — orquestador compartido.
- `Managers/Form/ManagerProfileFormScreen.jsx` — form de perfil.
- `Managers/Form/OwnerPermissionFormScreen.jsx`, `ManagerPermissionFormScreen.jsx`, `FrontDeskPermissionFormScreen.jsx` — matrices de permisos por profile.
- `Managers/Form/SelectBarberTypeScreen.jsx` — selector dual profile.
- `Managers/Form/OwnerBarberPermissionFormScreen.jsx` — permisos combinados owner+barbero.
- `Users/Form/UserLocationFormScreen.jsx` — asignación de sucursales.
- Vista: se usa `TeamViewTabs` (ver [[Barber View]]).

### Estado y contextos
Ver [[Barber Commission Form]] — comparten `TeamFormTabs`.

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| POST | `app/team` | Submit create | Body varía según profile y `locationId`. |
| PUT | `app/team/:id` | Submit update | Igual. |

Los sub-forms hacen `GET` sobre catálogos (`team/params`, `configuration/permissions`, locations, etc.).

### Dependencias externas
- `react-hook-form`, `react-i18next`.

### Notas de implementación
- Las rutas usan el "type" (`business|manager|receptionist`) como discriminador visual/routing pero el profile numérico se pasa por `state.profile`.
- Enlaces cruzados: [[Barbers List]], [[Barber Commission Form]], [[Barber Rent Form]], [[Barber View]].
