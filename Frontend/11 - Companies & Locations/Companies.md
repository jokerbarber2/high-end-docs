# Companies

## Ruta

`/companies`

## Funcional

### Descripción
Listado de empresas. Cada empresa representa la entidad legal/corporativa de la barbería. Un usuario administrador puede tener acceso a varias.

### Flujos
1. Al entrar carga `GET companies` y renderiza `TableCompanies` con columnas: nombre, identificación, teléfono, estado (chip), acciones.
2. Acciones por fila (dependen de permisos): view (`/companies/view/:id`), update (`/companies/edit/:id`), delete, active/inactive, refresh.
3. Búsqueda por id, nombre, teléfono o identificación.
4. `HeaderScreen` con título y descripción sin acciones (`actions=[]` en el código actual).

**Flujos alternativos / edge cases**
- El botón de crear no se expone desde el header en el estado actual (se accede al form vía otros flujos como onboarding o desde el sub-menú `menus["Company"]`).
- Delete llama `DELETE companies/:id`.

### Roles con acceso
- `companies` en `app.permissions`. Normalmente Owner/Admin.

### Sub-funcionalidades / acciones
- Ver, editar, eliminar empresa.
- Activar/desactivar empresa.

---

## Técnico

### Componentes
- `src/components/Migrar/screens/Companies/Companies.jsx` — pantalla principal.
- `src/components/Migrar/screens/Companies/TableCompanies.jsx` — tabla con acciones.
- `src/components/Migrar/HeaderScreen/HeaderScreen.jsx`.
- `react-data-table-component`.

### Estado y contextos
- `useState`: `data`, `menus`, `permissions`.
- `useContext(AppContext)` — `app.permissions`, `app.menus`.
- Hooks: `useFetch`, `HandlerApp`.

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| GET | `companies` | On mount | — |
| DELETE | `companies/:id` | Delete | — |
| PUT | `companies/:id` | Active/inactive | Body `{action:'updateStatus', status}`. |

### Dependencias externas
- `react-data-table-component`, `react-i18next`.

### Notas de implementación
- El componente lee `parent="Company"` pero en el AppContext los menús vienen bajo esa key también, no confundir.
- Enlaces cruzados: [[Company Form]], [[Company View]], [[Locations]].
