# Add Products to Locations

## Ruta

`/products/add`

## Funcional

### Descripción
Pantalla equivalente a [[Activate Service (Location)]] pero para productos. Permite activar/desactivar productos en la sucursal actual (`app.locationId`) mediante switches.

### Flujos
1. Si no hay `locationId` redirige a `/products`.
2. Carga `GET products-company` (todos los productos con `product_active_in_location`).
3. Deriva el estado local `locationStatus` con los productos activos.
4. Usuario alterna switches en cada `CardWithSwitch`.
5. Save envía `PUT products-company/:locationId` con `{products: [{product_id}, ...]}` (solo activos). Redirige a `/products` screen 0.

**Flujos alternativos / edge cases**
- Cambio automático al cambiar `app.locationId`.

### Roles con acceso
- Aparece como acción del header de [[Products]] solo si `products/locations` incluye `active`, hay `locationId` y perfil ≠ 5/6.

### Sub-funcionalidades / acciones
- Toggle por producto.
- Guardar/Cancelar.

---

## Técnico

### Componentes
- `src/components/pages/Products/ProductLocationsList/ProductAddlocationsTabs.jsx` — contenedor con `HeaderEditScreen`.
- `src/components/pages/Products/ProductLocationsList/ProductAddLocation.jsx` — listado con switches.
- `src/components/CardWithSwitch/CardWithSwitch.jsx`.

### Estado y contextos
- `useState`: `data`, `productCount`, `locationStatus`.
- `useContext(AppContext)` — `app.locationId`, `app.profile`.
- Hooks: `useFetch`, `HandlerApp`.

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| GET | `products-company` | On mount | Devuelve todos los productos con estado por sucursal. |
| PUT | `products-company/:locationId` | Save | Body `{products: [{product_id}]}` (solo activos). |

### Dependencias externas
- `react-i18next`.

### Notas de implementación
- El listado usa `CardWithSwitch` (reutilizado con Services Activate).
- Enlaces cruzados: [[Products]], [[Product Form]], [[Activate Service (Location)]].
