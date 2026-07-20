# Customer Reputation

## Rutas

- `/customer/reputation` — listado.
- `/customer/reputation/view/:id` — vista.
- `/customer/reputation/create` — creación.
- `/customer/reputation/edit/:id` — edición.

## Funcional

### Descripción
CRUD de reputación (valoración) de clientes. Cada registro asocia un cliente con un `customerreputation_rating`. Sirve como refuerzo del comportamiento del cliente en la barbería (independiente del sistema de "attitude" que se reporta desde el detalle del cliente).

### Flujos
1. **Listado**: `GET customer/reputation` → tabla con id, nombre del cliente y rating. Filtro por cliente y búsqueda por texto.
2. **Crear/editar** (`CustomerReputationForms`): flujo estándar `POST/PUT customer/reputation`.
3. **Vista** (`CustomerReputationView`): solo lectura.
4. Acciones estándar: view / update / delete / active / inactive / refresh.

**Flujos alternativos / edge cases**
- El componente comparte la misma estructura genérica que [[Customer Notes]].

### Roles con acceso
- Requiere `app.permissions["customer/reputation"]` con `view`/`create`/`update`/`delete`.

### Sub-funcionalidades / acciones
- Filtrar por cliente.
- Buscar.
- CRUD estándar.

---

## Técnico

### Componentes
- `src/components/pages/CustomerReputation/CustomerReputation.jsx` — listado.
- `src/components/pages/CustomerReputation/CustomerReputationForms.jsx` — form.
- `src/components/pages/CustomerReputation/CustomerReputationView.jsx` — vista.
- `react-data-table-component`.
- `utils/BoldSelect`.

### Estado y contextos
- `useState`: `data`, `permissions`, `menus`, `filters` (customer list), `filterText`, `resetPaginationToggle`.
- `useContext(AppContext)`.
- `useFetch`, `HandlerApp`.

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| GET | `customer/reputation` | On mount lista | Lista completa. |
| GET | `customer/reputation/:id` | On mount edit/view | Detalle. |
| POST | `customer/reputation` | Submit create | Crear. |
| PUT | `customer/reputation/:id` | Submit edit / active / inactive | Actualiza. |
| DELETE | `customer/reputation/:id` | Delete | Elimina. |

### Dependencias externas
- `react-data-table-component`.

### Notas de implementación
- Estructura casi idéntica a [[Customer Notes]] (mismo patrón de `handlerAction`, `optionRequest`, `deleteRow`).
- Texto "En esta sección podrás tener todo el control de tus productos." también hardcoded — mismo bug menor.
- Enlaces cruzados: [[Customer Notes]], [[Customer View (Tabs)]].
