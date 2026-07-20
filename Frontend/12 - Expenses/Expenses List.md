# Expenses List

## Ruta

`/expenses/`

## Funcional

### Descripción
Pantalla principal del módulo de gastos con dos tabs: **Fixed** (recurrentes) y **Variable** (puntuales). Cada tab carga su propia lista.

### Flujos
1. Al entrar carga la tab inicial (por defecto Fixed, según `location.state.screen`).
2. `HeaderScreen` con acciones Create Fixed y Create Variable (según permisos).
3. Tab Fixed (`FixedExpensesScreen`):
   - `GET expenses/fixed` → tabla con nombre, frecuencia, valor y acciones.
   - Búsqueda por nombre/frecuencia/valor.
   - Acciones: view (`/expenses/fixed/view/:id`), update (`/expenses/fixed/edit/:id`), delete (modal + `DELETE expenses/fixed/:id`).
4. Tab Variable (`VariableExpensesScreen`):
   - `GET expenses/variable` → tabla con nombre, valor y acciones.
   - Acciones análogas: view/edit/delete (`/expenses/variable/*`, `DELETE expenses/variable/:id`).

**Flujos alternativos / edge cases**
- Empty state con CTA para crear el primer gasto (si hay `create`).
- Los formularios se abren en rutas dedicadas (no modales).
- Cambio de sucursal recarga ambos tabs.

### Roles con acceso
- `expenses` en `app.permissions` (view/create/update/delete).
- **Owner/Admin/Manager** — CRUD.
- **Barber** — normalmente sin acceso.

### Sub-funcionalidades / acciones
- Tab Fixed: listado + acciones.
- Tab Variable: listado + acciones.
- Crear fixed / Crear variable.

---

## Técnico

### Componentes
- `src/components/pages/Expenses/ExpensesList/ExpensesTabs.jsx` — contenedor.
- `src/components/pages/Expenses/ExpensesList/FixedExpensesScreen.jsx` — tab Fixed.
- `src/components/pages/Expenses/ExpensesList/VariableExpensesScreen.jsx` — tab Variable.
- `src/components/atoms/Tabs/TabsNavigationsList.jsx`.
- `src/components/Migrar/HeaderScreen/HeaderScreen.jsx`.
- `src/components/atoms/CentralModal/CentralModal.jsx` — confirm delete.
- `react-data-table-component`.

### Estado y contextos
- `useState`: `actions`, `data`, `filterText`, `permissions`, `filteredData`, `modalVisible`, `idExpense`, `showResult`.
- `useContext(AppContext)` — `app.permissions`, `app.profile`, `app.locationId`.
- Hooks: `useFetch`, `HandlerApp`.

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| GET | `expenses/fixed` | Tab Fixed on mount | — |
| DELETE | `expenses/fixed/:id` | Delete fixed | — |
| GET | `expenses/variable` | Tab Variable on mount | — |
| DELETE | `expenses/variable/:id` | Delete variable | — |

### Dependencias externas
- `react-data-table-component`, `react-i18next`.

### Notas de implementación
- Ambas listas usan la misma key de permisos (`expenses`); comentarios en el código muestran que se planeó separar (`expenses/fixed` / `expenses/variables`) pero no se hizo.
- Estilo con customStyles inline en la tabla (padding, min-height) — consistente entre las dos tabs.
- Enlaces cruzados: [[Expenses Fixed]], [[Expenses Variable]].
