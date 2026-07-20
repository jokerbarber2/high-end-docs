# Product Form

## Ruta

`/products/create` — creación
`/products/edit/:id` — edición

## Funcional

### Descripción
Wizard/tabs para crear o editar un producto. La estructura cambia según haya sucursal seleccionada: sin sucursal presenta **General → Product Location → Advanced**; con sucursal presenta **General → Advanced**.

### Flujos
1. `HeaderEditScreen` con opción de cancelar (modal).
2. Tab General: nombre, descripción, imagen, precio, categoría, subcategoría, marca, proveedor, stock inicial, unidad, taxes.
3. Tab Product Location (business admin): asigna el producto a sucursales con stock y precio por sucursal.
4. Tab Advanced: SKU, códigos de barra, min stock, storage, notas.
5. Botón inferior: "Continue" mientras no sea el último tab, "Save" en el último. Edición: siempre "Save" y envía todo.
6. Guardar: `POST app/products` (crear) o `PUT app/products/:id` (editar). Redirige a `/products` con screen 1.

**Flujos alternativos / edge cases**
- Body armado según sucursal:
  - Con sucursal: `{products_form, advance_form}`.
  - Sin sucursal: `{products_form, product_location_form, advance_form}`.
- `maxIndex` guarda el tab más avanzado alcanzado.

### Roles con acceso
- Requiere `create` o `update` en `app.permissions["products"]`.

### Sub-funcionalidades / acciones
- Subir imagen del producto.
- Asignar a categorías/subcategorías.
- Definir stock por sucursal (business).
- Guardar/Cancelar con confirmación.

---

## Técnico

### Componentes
- `src/components/pages/Products/ProductsForm/ProductsFormTabs.jsx` — contenedor.
- `src/components/pages/Products/ProductsForm/ProductsForm.jsx` — tab General.
- `src/components/pages/Products/ProductsForm/ProductsFormAvanced.jsx` — tab Advanced.
- `src/components/pages/Products/ProductsForm/ProductLocationForm.jsx` — tab Product Location.
- `src/components/pages/Products/ProductsForm/Product.css` — estilos.
- `src/components/Migrar/HeaderScreen/HeaderEditScreen.jsx`.
- `src/components/atoms/Tabs/TabsNavigationForm.jsx` — wizard.

### Estado y contextos
- `useState`: `actions`, `screens`, `index`, `maxIndex`, `maxIndexForm`, `sendForm`, `sendData`, `productId`, `generalForm`, `locationForm`, `advanceForm`.
- `useContext(AppContext)` — `app.locationId`, `app.profile`.
- `useMemo` (`actionCalculate`) para construir tabs.

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| POST | `app/products` | Crear | Body con formularios agregados. |
| PUT | `app/products/:id` | Editar | Idem. |

### Dependencias externas
- `react-hook-form`, `react-i18next`, MUI.

### Notas de implementación
- El patrón sigue exactamente el de [[Service Form]] (`sendForm`/`sendData`, `SEND|<random>`).
- Enlaces cruzados: [[Products]], [[Product View]], [[Add Products to Locations]].
