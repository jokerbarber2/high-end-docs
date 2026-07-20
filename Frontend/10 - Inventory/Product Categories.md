# Product Categories

## Ruta

Listado embebido en tab "Categorías" de [[Products]] (`ProductList/Categories.jsx`).
`/categories/create` — creación
`/categories/edit/:id` — edición
`/categories/view/:id` — detalle con lista de productos
`/addProductsCategories/:id` — agregar productos existentes a la categoría
`/removeProductsCategories/:id` — quitar productos de la categoría

## Funcional

### Descripción
CRUD de categorías de productos. Cada categoría agrupa productos y aparece en filtros y reportes. Existe una categoría reservada "Uncategorized" con opciones limitadas.

### Flujos
1. **Listado (tab Categorías)**: `GET products-categories` → cards con imagen, nombre, contador de productos y precio. Click en card navega a `/categories/view/:id`.
2. **View (`CategoriesView`)**: carga `GET products-categories/:id`; muestra header con acciones y `DataTable` con los productos asociados.
   - Acciones: Add products → `/addProductsCategories/:id`; Remove products → `/removeProductsCategories/:id`; Update → `/categories/edit/:id`; Delete → confirm + `DELETE products-categories/:id`.
   - Si el nombre es "Uncategorized" se ocultan Update y Delete.
3. **Create/Edit (`CategoriesForms`)**: nombre, descripción, imagen. `POST products-categories` (crear) o `PUT products-categories/:id` (editar). Redirige a `/products` screen 1.
4. **AddProductsCategories**: lista todos los productos (`GET products-categories/add/products/:id`) con preselección de los ya asociados; permite marcar/desmarcar y guardar (por definir endpoint POST/PUT).
5. **RemoveProductsCategories**: lista los productos actualmente en la categoría (`GET products-categories/remove/...`) para quitar en batch.

**Flujos alternativos / edge cases**
- Filtro por sucursal: `GET products-categories/filter?location_id=` (usado en la tab Categorías del listado).
- Uncategorized: Delete/Update ocultos, evitar borrado accidental.
- Delete redirige a `/products` screen 1 (tab Categorías).

### Roles con acceso
- `products-categories` en `app.permissions` (create/update/delete/view).

### Sub-funcionalidades / acciones
- Crear/Editar/Eliminar categoría.
- Agregar productos existentes a una categoría (batch).
- Quitar productos (batch).
- Ver productos de una categoría.

---

## Técnico

### Componentes
- `src/components/pages/Products/ProductList/Categories.jsx` — tab listado dentro de Products.
- `src/components/pages/Products/ProductsCategories/CategoriesView.jsx` — detalle + tabla productos.
- `src/components/pages/Products/ProductsCategories/CategoriesForms.jsx` — create/edit.
- `src/components/pages/Products/ProductsCategories/AddProductsCategories.jsx` — selector productos a asociar.
- `src/components/pages/Products/ProductsCategories/RemoveProductsCategories.jsx` — selector productos a quitar.
- `src/components/pages/Products/ProductsCategories/CategorieStyle.css`.
- `src/components/atoms/Cards/Categories/CategoriesCard.jsx` — card usada en listado.
- `src/components/atoms/CentralModal/CentralModal.jsx` — confirm delete.
- `src/components/Migrar/HeaderScreen/HeaderViewScreen.jsx` / `HeaderEditScreen.jsx`.
- `src/components/Migrar/BoldUploadImage/BoldUploadImage.jsx` — subir imagen.

### Estado y contextos
- `useState`: `data`, `dataFilter`, `title`, `description`, `optionsVisible`, `actions`, `modalType`, `filterText`, `rowsSelected`, `selectedIds`, `formData`, `showResult`.
- `useContext(AppContext)` — `app.permissions`, `app.locations`, `app.locationId`, `app.profile`.
- `react-hook-form`.
- Hooks: `useFetch`, `HandlerApp`.

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| GET | `products-categories` | Listado | — |
| GET | `products-categories/filter?location_id=` | Filtro sucursal | — |
| GET | `products-categories/:id` | View + Edit | View incluye array `products`. |
| POST | `products-categories` | Crear | — |
| PUT | `products-categories/:id` | Editar | — |
| DELETE | `products-categories/:id` | Delete | — |
| GET | `products-categories/add/products/:id` | Cargar productos disponibles | Retorna `productcategory_active` para preselección. |
| GET | `products-categories/remove/...` | Cargar productos removibles | — |

### Dependencias externas
- `react-data-table-component`, `react-i18next`, MUI (`Avatar`, `Divider`).

### Notas de implementación
- Los endpoints add/remove exponen listas para batch pero el POST/PUT final para persistir la selección debe verificarse en `AddProductsCategories.jsx` (fuera del snippet leído).
- Uncategorized se filtra por nombre exacto ("uncategorized") en `CategoriesView` — deuda técnica: mejor usar flag desde backend.
- Enlaces cruzados: [[Products]], [[Product Form]], [[Subcategories]].
