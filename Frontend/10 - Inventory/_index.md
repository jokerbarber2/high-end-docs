---
title: Inventory
tags: [barberlytics, frontend, inventory, index]
updated: 2026-07-20
type: index
---
# Inventory

Index of the inventory module. It covers products (retail), product categories, subcategories, brands, suppliers, storages, and the management of products per location.

## Screens

- [[Products]] — Main listing `/products` with Products and Categories tabs.
- [[Product Form]] — Create/edit a product (`/products/create`, `/products/edit/:id`).
- [[Product View]] — Product detail (`/products/view/:id`).
- [[Add Products to Locations]] — Activate products in the current location (`/products/add`).
- [[Product Categories]] — Product category CRUD (`/categories/*`, `/addProductsCategories/:id`, `/removeProductsCategories/:id`).
- [[Subcategories]] — Subcategories form (`/inventory/subcategories/create`, `/inventory/subcategories/edit/:id`).
- [[Brands]] — Brands listing and CRUD (`/inventory/brands/*`).
- [[Suppliers]] — Suppliers listing and CRUD (`/inventory/suppliers/*`).
- [[Storages]] — Storages listing and CRUD (`/inventory/storages/*`).
- [[Product Locations]] — Alternate per-location product CRUD (`/configuration/locations/products/*`).

## Main endpoints

| Resource | Base endpoint |
|---------|---------------|
| Products | `products`, `app/products` |
| Product categories | `products-categories` |
| Categories: add/remove products | `products-categories/add/products/:id`, `products-categories/remove/products/:id` |
| Subcategories | `inventory/subcategories` |
| Brands | `inventory/brands` |
| Suppliers | `inventory/suppliers` |
| Storages | `inventory/storages` |
| Product activation per location | `products-company` (GET) / `products-company/:locationId` (PUT) |
| Products per location (alternate) | `configuration/locations/products` |

## Permissions

Keys in `app.permissions`:
- `products` — main product CRUD.
- `products-categories` — category CRUD + `add`/`remove` products.
- `products/locations` — `active` to activate products per location.
- `inventory/brands` — brands CRUD.
- `inventory/suppliers` — suppliers CRUD.
- `inventory/storages` — storages CRUD.
- `inventory/subcategories` — subcategories CRUD.
- `configuration/locations/products` — per-location products CRUD (variant).

## Notes

- The UI uses `AppContext` to condition tabs and endpoints: with no location (`locationId === ""`) the forms add a "Product Location" tab.
- Many listings in this module (brands, suppliers, storages) follow the old pattern (`DataTable` + `BoldSelect`), while Products already uses the new pattern with `HeaderScreen` and `TabsNavigationsList`.
