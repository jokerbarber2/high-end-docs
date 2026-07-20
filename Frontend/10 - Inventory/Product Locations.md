# Product Locations

## Ruta

`/configuration/locations/products` — listado
`/configuration/locations/products/view/:id` — vista
`/configuration/locations/products/create` — crear
`/configuration/locations/products/edit/:id` — editar

## Funcional

### Descripción
CRUD alterno para la relación producto-sucursal. A diferencia de [[Add Products to Locations]] (que sólo activa/desactiva), esta pantalla permite editar el detalle del producto en la sucursal (stock, precio, umbrales, etc.).

### Flujos
1. Requiere `app.locationId`. Si no hay, muestra alerta.
2. Listado: `GET configuration/locations/products?location=<id>&action=frontendLocation`.
3. Acciones estándar: view/update/delete (delete deshabilitado en el switch), active/inactive/refresh.
4. Formulario propio para editar detalle de un producto en la sucursal.

**Flujos alternativos / edge cases**
- Este flujo tiene autor "PAULA" según comentario en Router.jsx.
- Es un flujo administrativo, no aparece en el menú principal del módulo de productos.

### Roles con acceso
- `configuration/locations/products` en `app.permissions`.

### Sub-funcionalidades / acciones
- Ver, editar, activar/desactivar producto en la sucursal.

---

## Técnico

### Componentes
- `src/components/pages/ProductsLocation2/ProductLocation2.jsx` — listado.
- `src/components/pages/ProductsLocation2/ProductLocation2View.jsx` — detalle.
- `src/components/pages/ProductsLocation2/ProductLocation2Form.jsx` — create/edit.
- `react-data-table-component`.

### Estado y contextos
- `useState`: `data`, `filteredItems`, `permissions`.
- `useContext(AppContext)` — `app.permissions`, `app.locationId`.
- Hooks: `useFetch`, `HandlerApp`.

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| GET | `configuration/locations/products?location=&action=frontendLocation` | Listado | — |
| GET | `configuration/locations/products/:id` | View / Edit | — |
| POST | `configuration/locations/products` | Crear | — |
| PUT | `configuration/locations/products/:id` | Editar / active / inactive | — |

### Dependencias externas
- `react-i18next`.

### Notas de implementación
- La carpeta se llama `ProductsLocation2` — la versión previa fue reemplazada.
- Enlaces cruzados: [[Products]], [[Add Products to Locations]], [[Locations]].
