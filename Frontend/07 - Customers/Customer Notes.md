# Customer Notes

## Rutas

- `/customer/notes` — listado.
- `/customer/notes/view/:id` — vista.
- `/customer/notes/create` — creación.
- `/customer/notes/edit/:id` — edición.

## Funcional

### Descripción
CRUD de notas asociadas a clientes. Cada nota vincula un `customer_id` con un `company_id` y guarda un texto (`customernote_text`). También hay una vía alterna para crear notas rápidamente desde el detalle del cliente ([[Customer View (Tabs)]] → `BodyNoteModal`).

### Flujos
1. **Listado**: `GET customer/notes` → tabla con id, nombre del cliente, compañía y acciones. Filtro por compañía y búsqueda por texto.
2. **Crear/editar** (`NotesForms`):
   - On mount llama `GET customer/notes?action=getParamsUpdate` para obtener catálogos de clientes y compañías.
   - Si hay `id`: `GET customer/notes/:id` y precarga.
   - Submit: `POST customer/notes` (crear) o `PUT customer/notes/:id` (actualizar) → redirige a `/customer/notes`.
3. **Vista** (`NotesView`): solo lectura.
4. Acciones estándar: view / update / delete / active / inactive / refresh.

**Flujos alternativos / edge cases**
- El listado usa el `child-menu` con los `menus[parent]` para navegación secundaria en la sección "Customers".
- `deleteRow` llama `DELETE customer/notes/:id`.
- `optionRequest` (active/inactive) llama `PUT customer/notes/:id` con `{action: 'updateStatus', status}`.

### Roles con acceso
- Requiere `app.permissions["customer/notes"]` con `view`/`create`/`update`/`delete`/`active`/`inactive`.

### Sub-funcionalidades / acciones
- Filtrar por compañía.
- Buscar por texto.
- Crear, editar, ver, eliminar.

---

## Técnico

### Componentes
- `src/components/pages/Notes/Notes.jsx` — listado.
- `src/components/pages/Notes/NotesForms.jsx` — form create/edit.
- `src/components/pages/Notes/NotesView.jsx` — vista.
- `react-data-table-component` `DataTable`.
- `utils/BoldSelect`, `BoldSelectValidated`.
- `@mui/material` `TextField`.

### Estado y contextos
- `useState`: `data`, `permissions`, `menus`, `filters`, `filterText`, `resetPaginationToggle`, `formData` (form).
- `useContext(AppContext)`.
- `useFetch`, `HandlerApp`.
- `react-hook-form` (`useForm`).

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| GET | `customer/notes` | On mount lista | Lista completa. |
| GET | `customer/notes` (con `action=getParamsUpdate`) | On mount form | Trae clientes y compañías. |
| GET | `customer/notes/:id` | On mount edit | Detalle. |
| POST | `customer/notes` | Submit create | Crea nota. |
| PUT | `customer/notes/:id` | Submit edit / active / inactive | Actualiza. |
| DELETE | `customer/notes/:id` | Delete | Elimina. |

### Dependencias externas
- `react-data-table-component`.
- `@mui/material`.
- `react-hook-form`.

### Notas de implementación
- El texto "En esta sección podrás tener todo el control de tus productos." está hardcoded — parece copiado de otra pantalla (bug/deuda menor).
- Hay una segunda pantalla de notas invocada desde [[Customer View (Tabs)]] (`BodyNoteModal`) que usa `customers/notes` con permisos separados.
- Enlaces cruzados: [[Customer View (Tabs)]], [[Customer Reputation]].
