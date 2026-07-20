# Transactions

## Rutas

- `/transactions` — listado.
- `/transactions/view/:id` — detalle read-only.

## Funcional

### Descripción
Módulo genérico de listado y visualización de transacciones (pagos capturados por el POS). Es una pantalla técnica-administrativa, no expuesta como reporte de negocio (para reportes, ver [[Business Tab]] / [[Payroll]]).

### Flujos
#### Listado (`/transactions`)
1. `sendRequest` → `GET transactions` → tabla con `tx_id`, `tx_code`, `tx_amount`.
2. Filtro de texto por `tx_id | tx_code | tx_amount`.
3. Acciones por row: `view`, `update`, `inactive`/`active` (según `permissions`).
4. Botones: `create` (no navegable, ruta no definida), `refresh`.

#### Detalle (`/transactions/view/:id`)
1. `GET transactions/:id` → muestra `tx_id`, `tx_code` y footer con `createdBy`, `createdAt`, `modifiedBy`, `modifiedAt`.

**Flujos alternativos / edge cases**
- El botón "create" navega a `/transactions/create` — pero esa ruta NO está declarada en `Router.jsx`. Feature muerta o pendiente.
- El botón `delete` está en el switch pero sin implementación (case vacío).
- `optionRequest` intenta `PUT transactions/:id` con `action: 'updateStatus', status: 0|1` para inactive/active — necesita soporte backend.

### Roles con acceso
- Depende del permission `transactions` en `app.permissions`. Acciones filtradas por `permissions.indexOf(action)`.

### Sub-funcionalidades / acciones
- Filtrar por texto.
- Ver detalle.
- Update / delete / inactive / active (via `handlerApp.actions()` con el prefijo `tx`).
- Selectable rows (checkbox column) — sin handler bulk.
- Pagination.

---

## Técnico

### Componentes
- `src/components/pages/Transactions/Transactions.jsx` (173 líneas) — listado.
- `src/components/pages/Transactions/TransactionsView.jsx` (78 líneas) — detalle.

### Estado y contextos
- `AppContext` — `permissions`.
- Estado local (`Transactions`): `data`, `filterText`, `resetPaginationToggle`, `permissions`.
- Estado local (`TransactionsView`): `data`, `title`.

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| GET | `transactions` | On mount + refresh | Lista completa. |
| GET | `transactions/:id` | On mount de TransactionsView | Detalle. |
| PUT | `transactions/:id` | Al `active`/`inactive` | Body `{action: 'updateStatus', status: 0|1}`. |

### Dependencias externas
- `react-data-table-component`.
- `react-i18next`, `react-router-dom`.

### Notas de implementación
- La ruta `/transactions/create` referenciada por el handler `create` NO existe → botón que no lleva a ninguna parte.
- `TransactionsView` muestra sólo ID y Code — información muy pobre para una vista de detalle. Deuda técnica: enriquecer con monto, tipo, cliente, bill relacionado, etc.
- `console.log(error)` en `Transactions.jsx:41` — debug dejado en producción.
- No hay traducción del título "Transaction:" en `TransactionsView.jsx:25` (hardcoded en inglés).
- Enlaces cruzados: [[Checkout Appointment]], [[Payroll]].
