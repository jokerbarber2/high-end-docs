# Expenses Variable

## Ruta

`/expenses/variable/create` — creación
`/expenses/variable/edit/:id` — edición
`/expenses/variable/view/:id` — detalle

## Funcional

### Descripción
Gestión de gastos variables (puntuales / no recurrentes). Cada gasto tiene nombre, valor, descripción y galería de comprobantes.

### Flujos
**Create/Edit (`ExpensesVariableForm`)**
1. Si hay `:id`, `GET expenses/variable/:id` rellena el form.
2. Usuario completa nombre, valor (`InputNumber`), descripción, galería (`UploadGallery`).
3. Submit: `POST expenses/variable` o `PUT expenses/variable/:id`. Redirige a `/expenses` con `state.screen = 1` (tab Variable).
4. Cancel con modal.

**View (`ExpensesVariableView`)**
1. `GET expenses/variable/:id` al montar.
2. `HeaderViewScreen` con Edit y Delete (según permisos).
3. Delete abre `CentralModal` → `DELETE expenses/variable/:id` → navega a `/expenses`.

**Flujos alternativos / edge cases**
- No requiere params previos (a diferencia de fixed, que carga frecuencias).
- El redirect post-save mantiene al usuario en el tab Variable.

### Roles con acceso
- `expenses` en `app.permissions` (view/create/update/delete).

### Sub-funcionalidades / acciones
- Crear / editar / ver / eliminar gasto variable.
- Subir comprobantes.

---

## Técnico

### Componentes
- `src/components/pages/Expenses/ExpensesForm/ExpensesVariableForm.jsx` — form create/edit.
- `src/components/pages/Expenses/ExpensesView/ExpensesVariableView.jsx` — detalle.
- `src/components/Migrar/HeaderScreen/HeaderEditScreen.jsx` / `HeaderViewScreen.jsx`.
- Inputs: `InputTextValidate`, `InputNumber`.
- `src/components/Migrar/componentes/files/UploadGallery.jsx`.
- `src/components/Migrar/componentes/InfoClient.jsx`.
- `src/components/atoms/CentralModal/CentralModal.jsx`.

### Estado y contextos
- `useState`: `formData` (expensevariable_name, expensevariable_value, expensevariable_description, expensevariable_gallery), `variableExpense`, `modalVisible`, `options`.
- `useContext(AppContext)` — `app.permissions`.
- `react-hook-form`.
- Hooks: `useFetch`, `HandlerApp`.

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| GET | `expenses/variable/:id` | Editar / View | — |
| POST | `expenses/variable` | Crear | — |
| PUT | `expenses/variable/:id` | Editar | — |
| DELETE | `expenses/variable/:id` | Delete | — |

### Dependencias externas
- `react-hook-form`, `react-i18next`, MUI (`Divider`).

### Notas de implementación
- Enlaces cruzados: [[Expenses List]], [[Expenses Fixed]].
