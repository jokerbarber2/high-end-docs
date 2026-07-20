# Suppliers

## Ruta

`/inventory/suppliers` — listado
`/inventory/suppliers/view/:id` — vista
`/inventory/suppliers/create` — crear
`/inventory/suppliers/edit/:id` — editar

## Funcional

### Descripción
CRUD de proveedores de productos. Los proveedores incluyen datos fiscales, ubicación, contacto y tiempo de entrega.

### Flujos
1. Listado: `GET inventory/suppliers`.
2. Acciones: view/update/delete/active/inactive/refresh (patrón estándar).
3. Formulario: nombre, tipo de identificación, número, teléfono/ext, website, dirección, país/estado/ciudad, tiempo de entrega, empresa vinculada.
4. `POST inventory/suppliers` / `PUT inventory/suppliers/:id`.

**Flujos alternativos / edge cases**
- Params dinámicos (`?action=getParamsUpdate`): tipos de identificación, países.
- Cascada country → states → cities (usa `HandlerCountriesStatesCities`).

### Roles con acceso
- `inventory/suppliers` en `app.permissions`.

### Sub-funcionalidades / acciones
- CRUD proveedor, activar/desactivar.

---

## Técnico

### Componentes
- `src/components/pages/Suppliers/Suppliers.jsx` — listado.
- `src/components/pages/Suppliers/SuppliersForms.jsx` — create/edit.
- `src/components/pages/Suppliers/SuppliersView.jsx` — detalle.
- `src/utils/BoldSelect.jsx`, `src/utils/BoldSelectValidated.jsx`.
- `react-data-table-component`.

### Estado y contextos
- `useState`: `data`, `formData` (company_id, supplier_name, tipo id, número, teléfono, website, dirección, delivery_time, country/state/city_code), params, `permissions`, `menus`.
- `useContext(AppContext)` — `app.permissions`, `app.menus`.
- `react-hook-form`.
- Hooks: `useFetch`, `HandlerApp`.

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| GET | `inventory/suppliers` | Listado | — |
| GET | `inventory/suppliers/:id` | View / Edit | — |
| GET | `inventory/suppliers?action=getParamsUpdate` | Al abrir form | Params. |
| POST | `inventory/suppliers` | Crear | — |
| PUT | `inventory/suppliers/:id` | Editar / active / inactive | Toggle body `{action:'updateStatus', status}`. |
| DELETE | `inventory/suppliers/:id` | Delete | — |

### Dependencias externas
- MUI (`TextField`), `react-hook-form`, `react-i18next`.

### Notas de implementación
- `parent = "Services"` en el estado — copy-paste heredado.
- Enlaces cruzados: [[Products]], [[Product Form]].
