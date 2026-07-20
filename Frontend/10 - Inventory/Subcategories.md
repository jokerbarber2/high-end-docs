# Subcategories

## Ruta

`/inventory/subcategories/create` — creación
`/inventory/subcategories/edit/:id` — edición

Nota: no existe listado dedicado en el router; las subcategorías se crean/editan y luego se consumen desde el formulario de productos.

## Funcional

### Descripción
Formulario para crear/editar subcategorías. Cada subcategoría pertenece a una categoría de productos y sirve para clasificarlos con mayor granularidad.

### Flujos
1. Al abrir se llama `GET inventory/subcategories?action=getParamsUpdate` para traer las categorías disponibles.
2. Si hay `:id`, se llama `GET inventory/subcategories/:id` y se rellena el formulario.
3. Usuario completa: categoría, nombre (inglés + español), descripción (inglés + español), imagen.
4. Submit: `POST inventory/subcategories` o `PUT inventory/subcategories/:id`. Redirige a `/inventory/subcategories`.

**Flujos alternativos / edge cases**
- Cancel: `nav(-1)` (vuelve atrás).
- La imagen se sube vía `BoldFilesUpload`.

### Roles con acceso
- `inventory/subcategories` en `app.permissions`.

### Sub-funcionalidades / acciones
- Seleccionar categoría padre.
- Nombre y descripción bilingüe.
- Subir imagen.

---

## Técnico

### Componentes
- `src/components/pages/Subcategories/SubcategoriesForm.jsx` — form único.
- `src/utils/BoldSelect.jsx` — selector de categoría.
- `src/utils/BoldFilesUpload.jsx` — subir imagen.
- MUI (`TextField`).

### Estado y contextos
- `useState`: `title`, `data`, `formData` (`category_id`, `subcategory_name`, `subcategory_description`, `subcategory_image`, `subcategory_slug`, `subcategory_num_products`), `categories`, `images`, `permissions`.
- `useContext(AppContext)` — `app.permissions`.
- Hooks: `useFetch`, `HandlerApp`.

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| GET | `inventory/subcategories?action=getParamsUpdate` | On mount | Trae categorías. |
| GET | `inventory/subcategories/:id` | Editar | — |
| POST | `inventory/subcategories` | Crear | Body incluye `subcategory_image` (array de imágenes). |
| PUT | `inventory/subcategories/:id` | Editar | Idem. |

### Dependencias externas
- MUI, `react-i18next`.

### Notas de implementación
- Este componente usa el patrón antiguo (`TextField` + manejo manual de state) en vez de `react-hook-form`. Candidato a modernizar.
- `nav("/inventory/subcategories")` al guardar, pero esa ruta no está definida en Router — probablemente redirige a `Error404`. Deuda técnica.
- Enlaces cruzados: [[Product Categories]], [[Products]].
