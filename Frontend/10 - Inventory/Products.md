# Products

## Ruta

`/products`

## Funcional

### Descripción
Pantalla principal del módulo de inventario. Presenta dos tabs (Productos y Categorías) y un `HeaderScreen` con acciones contextuales para crear productos/categorías y activar productos en la sucursal actual.

### Flujos
1. Al entrar carga la tab por defecto (`state.screen = 0` → Productos).
2. La tab "Productos" ejecuta `GET products`. Puede filtrarse por categoría, sucursal (si `locationId === ""`) y buscador libre.
3. La tab "Categorías" ejecuta `GET products-categories` y muestra cada categoría como card. Al click navega a `/categories/view/:id` ([[Product Categories]]).
4. Acciones en la tabla: view (`/products/view/:id`), update (`/products/edit/:id`), delete (modal confirmación → `DELETE products/:id`).
5. Header muestra acciones dinámicas:
   - Create product (requiere `create` en `products`).
   - Create category (requiere `create` en `products-categories`).
   - Activate products in barbershop (requiere `active` en `products/locations`, `locationId` seleccionado y profile ≠ 5/6). Navega a `/products/add`.

**Flujos alternativos / edge cases**
- Filtro por sucursal cuando business admin sin `locationId`: usa `GET products/filter?location_id=...` (devuelve `product_active` derivado del status por sucursal).
- Delete: `CentralModal` + `DELETE products/:id`.
- Empty state con CTA para crear el primer producto.

### Roles con acceso
- **Owner/Admin/Manager (1/2/3/4)** — CRUD completo.
- **Receptionist** — según permisos configurados.
- **Barber (5/6)** — no ven la acción de "activate", generalmente solo `view`.

### Sub-funcionalidades / acciones
- Tab Productos con filtros + tabla.
- Tab Categorías con cards (ver [[Product Categories]]).
- Crear producto, categoría.
- Activar productos por sucursal → [[Add Products to Locations]].
- Ver, editar, eliminar producto.

---

## Técnico

### Componentes
- `src/components/pages/Products/ProductList/ProductsTabs.jsx` — contenedor con `HeaderScreen` + `TabsNavigationsList`.
- `src/components/pages/Products/ProductList/Products.jsx` — tab Productos (`DataTable`).
- `src/components/pages/Products/ProductList/Categories.jsx` — tab Categorías (`CategoriesCard`).
- `src/components/atoms/Tabs/TabsNavigationsList.jsx`.
- `src/components/Migrar/HeaderScreen/HeaderScreen.jsx`.

### Estado y contextos
- `useState`: `data`, `dataFilter`, `filters` (categories/locations), `filterText`, `openModal`, `selectedId`, `locations`, `menus`, `permissions`, `showResult`.
- `useContext(AppContext)` — `app.permissions`, `app.locationId`, `app.locations`, `app.profile`, `app.menus`.
- Hooks: `useFetch`, `HandlerApp`.

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| GET | `products` | On mount / cambio sucursal | — |
| GET | `products/filter?location_id=` | Filtro por sucursal | — |
| GET | `products-categories` | On mount tab Categorías | — |
| DELETE | `products/:id` | Confirmar borrado | — |

### Dependencias externas
- `react-data-table-component`, `react-i18next`.

### Notas de implementación
- El botón "Product barbershop active" solo aparece con `locationId` presente y perfiles distintos a barber.
- Enlaces cruzados: [[Product Form]], [[Product View]], [[Product Categories]], [[Add Products to Locations]], [[Product Locations]].
