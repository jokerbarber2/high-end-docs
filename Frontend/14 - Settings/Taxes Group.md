# Taxes Group

## Ruta

- `/configuration/taxesgroup` — listado.
- `/configuration/taxesgroup/view/:id` — detalle.
- `/configuration/taxesgroup/create` — crear.
- `/configuration/taxesgroup/edit/:id` — editar.

## Funcional

### Descripción
Vista legacy (basada en `DataTable`) para gestionar grupos de impuestos. Coexiste con `/sales-taxes` (que es la versión nueva basada en cards + modal). Ambas apuntan al mismo recurso backend `configuration/taxesgroup` / `settings/taxesgroup`.

### Flujos
1. Usuario entra a `/configuration/taxesgroup`.
2. Valida que `app.locationId` esté seleccionado (`handlerApp.showAlertLocation()` si no).
3. `GET configuration/taxesgroup?location=<id>` → devuelve grupos con `taxes[]`.
4. Se listan en `DataTable` con columnas `id`, `taxgroup_name`, `tax_associated`, `action`.
5. Acciones por fila (create, view, update, delete) vía `handlerApp.actions()`.

**Flujos alternativos / edge cases**
- Sin locación seleccionada: `data = []` y muestra alerta.
- Botón `create` requiere `permissions?.indexOf("create") !== -1`.
- Filtros de la UI están comentados (dead code).

### Roles con acceso
- Depende de `app.permissions["configuration/taxesgroup"]`.

### Sub-funcionalidades / acciones
- Ver / crear / editar / borrar grupo.
- Cambiar status active/inactive.
- Refrescar.

---

## Técnico

### Componentes
- `src/components/pages/TaxesGroup/TaxesGroup.jsx` — listado.
- `src/components/pages/TaxesGroup/TaxesGroupForm.jsx` — create/edit.
- `src/components/pages/TaxesGroup/TaxesGroupView.jsx` — detalle.
- `react-data-table-component`.

### Estado y contextos
- `AppContext` — `app.permissions`, `app.menus`, `app.locationId`.
- Estado local: `data`, `permissions`, `menus`, `filterText`, `resetPaginationToggle`.

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| GET   | `configuration/taxesgroup?location=<id>` | On mount y al cambiar location | — |
| PUT   | `configuration/taxesgroup/:id` | Al cambiar status | Envía `action: 'updateStatus'`. |
| DELETE| `configuration/taxesgroup/:id` | Al borrar | — |

### Dependencias externas
- `react-data-table-component`, `react-i18next`.

### Notas de implementación
- **Duplica funcionalidad** con [[Sales Taxes]] (`TaxesScreen.jsx`). Deuda: consolidar en una sola vista.
- El texto "En esta sección podrás tener todo el control de tus taxes." está hardcoded en español.
- Enlaces cruzados: [[Sales Taxes]], [[Settings Root]].
