# Brands

## Ruta

`/inventory/brands` — listado
`/inventory/brands/view/:id` — vista
`/inventory/brands/create` — crear
`/inventory/brands/edit/:id` — editar

## Funcional

### Descripción
CRUD de marcas de productos. Se consumen en el formulario de productos como selector.

### Flujos
1. Listado: `GET inventory/brands` en `DataTable`.
2. Acciones por fila: view (`/inventory/brands/view/:id`), update (`/inventory/brands/edit/:id`), delete (`DELETE inventory/brands/:id`), active/inactive (toggle).
3. Búsqueda por texto.
4. Formulario: campo único `brand_name`.
5. Crear: `POST inventory/brands`; editar: `PUT inventory/brands/:id`.

**Flujos alternativos / edge cases**
- Refresh manual desde la tabla.

### Roles con acceso
- `inventory/brands` en `app.permissions`.

### Sub-funcionalidades / acciones
- Crear, ver, editar, eliminar, activar/desactivar marca.

---

## Técnico

### Componentes
- `src/components/pages/Brands/Brands.jsx` — listado.
- `src/components/pages/Brands/BrandsForms.jsx` — create/edit.
- `src/components/pages/Brands/BrandsView.jsx` — detalle.
- `react-data-table-component`.
- `src/utils/BoldSelect.jsx`.

### Estado y contextos
- `useState`: `data`, `permissions`, `menus`, `filters`, `filterText`, `formData`.
- `useContext(AppContext)` — `app.permissions`, `app.menus`.
- `react-hook-form`.
- Hooks: `useFetch`, `HandlerApp`.

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| GET | `inventory/brands` | Listado | — |
| GET | `inventory/brands/:id` | View / Edit | — |
| GET | `inventory/brands?action=getParamsUpdate` | Al abrir el form | — |
| POST | `inventory/brands` | Crear | — |
| PUT | `inventory/brands/:id` | Editar / active / inactive | Toggle usa body `{action:'updateStatus', status}`. |
| DELETE | `inventory/brands/:id` | Delete | — |

### Dependencias externas
- MUI (`TextField`), `react-hook-form`, `react-i18next`.

### Notas de implementación
- El componente registra `parent = "Services"` en el estado de menús — probable copy-paste; el módulo real es Inventory.
- Enlaces cruzados: [[Products]], [[Product Form]].
