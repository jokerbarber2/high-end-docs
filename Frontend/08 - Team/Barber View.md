# Barber View

## Rutas

- `/team/barbers/view/:type/:id` — detalle barbero commission/rent.
- `/team/managers/view/:id` — usa el mismo componente para managers/owner/receptionist.

## Funcional

### Descripción
Pantalla de detalle con navegación por pestañas para cualquier miembro del equipo. Ajusta tabs y acciones según `profile` (owner 3, admin 4, barber commission 5, barber rent 6, receptionist 7) y `app.locationId`. Header con acciones: editar, bloquear/desbloquear, eliminar (solo si `user_principal !== 1`).

### Sub-tabs
Se calculan dinámicamente:

**Con `locationId`:**
- Profile 5 (barber commission): Profile, Services, Compensation, Schedule, Permissions, Options.
- Profile 6 (barber rent): Profile, Services, Payments, Schedule, Permissions, Options.
- Profile 3 / 4 / 7: Profile, Permissions.

**Sin `locationId`:**
- Profile 5: Profile, Locations, Compensation, Schedule, Permissions, Options.
- Profile 6: Profile, Locations, Payments, Schedule, Permissions, Options.
- Profile 3: Profile, Permissions (Owner).
- Profile 4/7: Profile, Locations, Permissions.

### Flujos
1. Se lee `profile` desde `location.state`.
2. Tab inicial por `?tab=` en query string.
3. Acciones del header según permisos y profile:
   - Edit → navega a `/team/barbers/edit/:type/:id` o `/team/managers/edit/business/:id`.
   - Block/Unlock → `PUT team/barbers/:id/{inactive|active}` o `team/managers/*` con `{profile_id, userbarber_active|user_active}`.
   - Delete → `PUT team/barbers/delele-users/:id` o `team/managers/delete-users/:id` con `{profile_id}`.
4. Textos del header (block/edit/delete) se traducen según profile via `useEffect` que setea `blockTitle`, `editTitle`, `deleteTitle`.

**Flujos alternativos / edge cases**
- `user_principal === 1` oculta la acción de eliminar.
- Cambiar estado (block/unlock) mantiene la misma pantalla y solo refresca `isActive`.

### Roles con acceso
Requiere permisos según profile:
- barber (5/6): `team/barbers` `update`/`delete`.
- manager (3/4/7): `team/managers` `update`/`delete`.

### Sub-funcionalidades / acciones
- Cambiar tab.
- Editar.
- Bloquear/desbloquear.
- Eliminar.

---

## Técnico

### Componentes
- `src/components/Migrar/screens/Team/TeamViewTabs.jsx` — orquestador.
- `Barbers/View/BarberProfileViewScreen.jsx`, `BarberServicesViewScreen.jsx`, `BarberCommissionCompensationView.jsx`, `BarberPaymentsViewScreen.jsx`, `BarberOptionsViewScreen.jsx`, `BarberRentPermissionsViewScreen.jsx`, `BarberCommissionPermissionsViewScreen.jsx`.
- `Users/View/UsersLocationViewScreen.jsx`, `UsersScheduleViewScreen.jsx`.
- `Managers/View/ManagersViewProfileScreen.jsx`, `OwnerPermissionViewScreen.jsx`, `ManagerPermissionViewScreen.jsx`, `FrontDeskPermissionViewScreen.jsx`.
- `Migrar/HeaderScreen/HeaderViewScreen`, `atoms/Tabs/TabsNavigationsList`.

### Estado y contextos
- `useState`: `blockTitle`, `editTitle`, `deleteTitle`, `actions`, `options`, `isActive`, `activeTab`, `userPrincipal`.
- `useContext(AppContext)` — permisos, profile, locationId.
- `useParams`: `id`, `type`, `screen`.
- `useLocation`: `state.profile`, `state.isActive`.
- `useSearchParams`: `tab`.
- `useFetch`, `HandlerApp`.

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| PUT | `team/barbers/:id/inactive` / `team/managers/:id/inactive` | Block | Body `{profile_id, [field]:0}`. |
| PUT | `team/barbers/:id/active` / `team/managers/:id/active` | Unlock | Body `{profile_id, [field]:1}`. |
| PUT | `team/barbers/delele-users/:id` / `team/managers/delete-users/:id` | Delete | Body `{profile_id}`. Endpoint tiene typo "delele" en la ruta. |

Cada sub-tab llama sus propios `GET team/usersbarber/:id` u homólogos.

### Dependencias externas
- `react-router-dom`.

### Notas de implementación
- Autor: Johan Reyes, 2024-12-30.
- El endpoint de delete tiene typo `delele-users` — respetar para no romper.
- `userPrincipalData` es un callback que un tab hijo (`BarberProfileViewScreen`, `ManagersViewProfileScreen`) invoca para reportar si el usuario es principal (`user_principal`), lo que altera visibilidad de "eliminar".
- Enlaces cruzados: [[Barbers List]], [[Barber Commission Form]], [[Barber Rent Form]], [[Managers & Receptionists]].
