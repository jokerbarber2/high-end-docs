# Expenses Fixed

## Ruta

`/expenses/fixed/create` — creación
`/expenses/fixed/edit/:id` — edición
`/expenses/fixed/view/:id` — detalle

## Funcional

### Descripción
Gestión de gastos fijos (recurrentes). Cada gasto tiene nombre, valor, frecuencia (mensual, quincenal, etc.), descripción y galería de comprobantes.

### Flujos
**Create/Edit (`ExpensesFixedForm`)**
1. Al montar carga `GET expenses/fixed/params` con `expensefixed_frequencies` para el selector de frecuencia.
2. Si hay `:id`, `GET expenses/fixed/:id` rellena el formulario.
3. Usuario completa nombre, valor (`InputNumber`), frecuencia (`InputSelect`), descripción y galería (`UploadGallery`).
4. Submit: `POST expenses/fixed` o `PUT expenses/fixed/:id`. Redirige a `/expenses`.
5. Cancel: modal via `HeaderEditScreen`.

**View (`ExpensesFixedView`)**
1. `GET expenses/fixed/:id` al montar.
2. `HeaderViewScreen` con acciones Edit y Delete.
3. Muestra información con `InfoClient` (nombre, valor, frecuencia, descripción, galería).
4. Delete abre `CentralModal` → `DELETE expenses/fixed/:id` → navega a `/expenses`.

**Flujos alternativos / edge cases**
- Sin galería no rompe el render.
- Cambio de sucursal no recarga la vista puntual (ya está cargada por id).

### Roles con acceso
- `expenses` en `app.permissions` (view/create/update/delete).

### Sub-funcionalidades / acciones
- Crear / editar / ver / eliminar gasto fijo.
- Subir comprobantes.

---

## Técnico

### Componentes
- `src/components/pages/Expenses/ExpensesForm/ExpensesFixedForm.jsx` — form create/edit.
- `src/components/pages/Expenses/ExpensesView/ExpensesFixedView.jsx` — detalle.
- `src/components/Migrar/HeaderScreen/HeaderEditScreen.jsx` / `HeaderViewScreen.jsx`.
- Inputs: `InputTextValidate`, `InputNumber`, `InputSelect`.
- `src/components/Migrar/componentes/files/UploadGallery.jsx`.
- `src/components/Migrar/componentes/InfoClient.jsx`.
- `src/components/atoms/CentralModal/CentralModal.jsx`.

### Estado y contextos
- `useState`: `frequency`, `formData` (expensefixed_name, expensefixed_value, expensefixed_frequency, expensefixed_description, expensefixed_gallery), `fixedExpense`, `modalVisible`, `options`.
- `useContext(AppContext)` — `app.permissions`.
- `react-hook-form`.
- Hooks: `useFetch`, `HandlerApp`.

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| GET | `expenses/fixed/params` | On mount form | Trae `expensefixed_frequencies`. |
| GET | `expenses/fixed/:id` | Editar / View | — |
| POST | `expenses/fixed` | Crear | — |
| PUT | `expenses/fixed/:id` | Editar | — |
| DELETE | `expenses/fixed/:id` | Delete | — |

### Dependencias externas
- `react-hook-form`, `react-i18next`, MUI (`Divider`).

### Notas de implementación
- Frecuencias vienen del backend; no están hardcoded.
- Enlaces cruzados: [[Expenses List]], [[Expenses Variable]].
