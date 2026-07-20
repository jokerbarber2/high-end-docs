# Users

## Rutas

- `/team/users` — listado.
- `/team/users/view/:id` — vista.
- `/team/users/create` — creación.
- `/team/users/edit/:id` — edición.

## Funcional

### Descripción
Listado alterno de miembros del equipo (todos los perfiles), pensado como una tabla plana con columnas name/company/location/profile/phone/email. Sirve como pantalla clásica de mantenimiento antes de que existiera [[Barbers List]] con tabs. Actualmente convive con Barbers List.

### Flujos
1. `GET team/users` → tabla con foto o iniciales, nombre, compañía, ubicación, profile, phone, email.
2. Filtros por compañía y perfil, búsqueda por texto.
3. Acciones CRUD estándar: create/view/update/delete/active/inactive/refresh.
4. Formularios `UsersForm` y vista `UsersView` para create/edit/view.

**Flujos alternativos / edge cases**
- No aplica el mismo header sofisticado que Barbers List.
- El botón "search" no ejecuta filtrado real (usa `filterText` sobre `filteredItems` client-side).

### Roles con acceso
- Requiere `app.permissions["team/users"]` con `view`/`create`/`update`/`delete`.

### Sub-funcionalidades / acciones
- Filtrar por perfil o compañía.
- Buscar.
- CRUD estándar.

---

## Técnico

### Componentes
- `src/components/pages/TeamMembers/Users.jsx` — listado.
- `src/components/pages/TeamMembers/UsersForm.jsx` — form create/edit.
- `src/components/pages/TeamMembers/UsersView.jsx` — vista.
- `components/molecules/Header` — cabecera.
- `react-data-table-component`.
- `utils/BoldSelect`.

### Estado y contextos
- `useState`: `data`, `permissions`, `menus`, `filters` (company, profile), `filterText`, `resetPaginationToggle`.
- `useContext(AppContext)`.
- `useFetch`, `HandlerApp` (`actions2`, `tableRowEditProps`, `getFiltersFromData`).

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| GET | `team/users` | On mount | Lista de usuarios. |
| GET | `team/users/:id` | On mount view/edit | Detalle. |
| POST | `team/users` | Submit create | — |
| PUT | `team/users/:id` | Submit edit / active / inactive | Body `{action, status}` para status. |
| DELETE | `team/users/:id` | Delete | — |

### Dependencias externas
- `react-data-table-component`.

### Notas de implementación
- Convive con [[Barbers List]]. En proyectos migrados podría deprecarse.
- Enlaces cruzados: [[Barbers List]], [[Barber Users (permissions & services)]].
