# Product View

## Ruta

`/products/view/:id`

## Funcional

### Descripción
Vista detallada de un producto con tabs. Sin sucursal muestra **General → Locations → Advanced**; con sucursal muestra **General → Advanced**.

### Flujos
1. `HeaderViewScreen` con acciones: Update, Delete y (condicionalmente) Product barbershop active.
2. Se cargan los datos en `ProductsView` (`GET products/:id` — dentro del componente).
3. Delete abre `CentralModal` → `DELETE products/:id` → redirige a `/products` screen 1.
4. Botón back navega a `/products` screen 0.

**Flujos alternativos / edge cases**
- Product barbershop active solo si `products/locations` incluye `active`, hay `locationId` y perfil ≠ 5/6.

### Roles con acceso
- Requiere `view` en `products`.

### Sub-funcionalidades / acciones
- Tab General (`ProductsView`): datos base.
- Tab Locations (`ProductViewLocation`): stock/precio por sucursal.
- Tab Advanced (`ProductsViewAvanced`): SKU, códigos, min stock.
- Update / Delete.

---

## Técnico

### Componentes
- `src/components/pages/Products/ProductsView/ProductsViewTabs.jsx` — contenedor.
- `src/components/pages/Products/ProductsView/ProductsView.jsx` — tab General.
- `src/components/pages/Products/ProductsView/ProductsViewAvanced.jsx` — tab Advanced.
- `src/components/pages/Products/ProductsView/ProductViewLocation.jsx` — tab Locations.
- `src/components/Migrar/HeaderScreen/HeaderViewScreen.jsx`.
- `src/components/atoms/Tabs/TabsNavigationsList.jsx`.
- `src/components/atoms/CentralModal/CentralModal.jsx`.

### Estado y contextos
- `useState`: `openModal`, `options`, `actions`.
- `useContext(AppContext)` — `app.permissions`, `app.locationId`, `app.profile`.
- `useParams` (`id`, `screen`).
- Hooks: `useFetch`, `HandlerApp`.

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| GET | `products/:id` | On mount (dentro de cada tab) | — |
| DELETE | `products/:id` | Confirmar delete | — |

### Dependencias externas
- `react-i18next`.

### Notas de implementación
- Enlaces cruzados: [[Products]], [[Product Form]], [[Add Products to Locations]].
