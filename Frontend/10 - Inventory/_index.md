# Inventory

Índice del módulo de inventario. Cubre productos (retail), categorías de productos, subcategorías, marcas, proveedores, almacenes y la gestión de productos por sucursal.

## Pantallas

- [[Products]] — Listado principal `/products` con tabs Productos y Categorías.
- [[Product Form]] — Crear/editar producto (`/products/create`, `/products/edit/:id`).
- [[Product View]] — Detalle de producto (`/products/view/:id`).
- [[Add Products to Locations]] — Activar productos en la sucursal actual (`/products/add`).
- [[Product Categories]] — CRUD de categorías de productos (`/categories/*`, `/addProductsCategories/:id`, `/removeProductsCategories/:id`).
- [[Subcategories]] — Formulario de subcategorías (`/inventory/subcategories/create`, `/inventory/subcategories/edit/:id`).
- [[Brands]] — Listado y CRUD de marcas (`/inventory/brands/*`).
- [[Suppliers]] — Listado y CRUD de proveedores (`/inventory/suppliers/*`).
- [[Storages]] — Listado y CRUD de almacenes (`/inventory/storages/*`).
- [[Product Locations]] — CRUD alterno de productos por sucursal (`/configuration/locations/products/*`).

## Endpoints principales

| Recurso | Endpoint base |
|---------|---------------|
| Productos | `products`, `app/products` |
| Categorías de productos | `products-categories` |
| Categorías: agregar/quitar productos | `products-categories/add/products/:id`, `products-categories/remove/products/:id` |
| Subcategorías | `inventory/subcategories` |
| Marcas | `inventory/brands` |
| Proveedores | `inventory/suppliers` |
| Almacenes | `inventory/storages` |
| Activación de productos por sucursal | `products-company` (GET) / `products-company/:locationId` (PUT) |
| Productos por sucursal (alterno) | `configuration/locations/products` |

## Permisos

Claves en `app.permissions`:
- `products` — CRUD principal de productos.
- `products-categories` — CRUD de categorías + `add`/`remove` de productos.
- `products/locations` — `active` para activar productos por sucursal.
- `inventory/brands` — CRUD marcas.
- `inventory/suppliers` — CRUD proveedores.
- `inventory/storages` — CRUD almacenes.
- `inventory/subcategories` — CRUD subcategorías.
- `configuration/locations/products` — CRUD productos por sucursal (variante).

## Notas

- La UI usa `AppContext` para condicionar tabs y endpoints: sin sucursal (`locationId === ""`) los formularios agregan tab "Product Location".
- Muchos listados de este módulo (marcas, proveedores, almacenes) siguen el patrón antiguo (`DataTable` + `BoldSelect`) mientras que Productos ya usa el patrón nuevo con `HeaderScreen` y `TabsNavigationsList`.
