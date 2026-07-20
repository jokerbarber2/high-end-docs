# Services Categories

## Ruta

Listado embebido en tab "Categorías" de [[Services List]].
`/services/categories/create` — creación
`/services/categories/edit/:id` — edición
Vista puntual dentro de un modal (`CentralModalOptions`) desde el listado.

## Funcional

### Descripción
Categorías con las que se agrupan los servicios. Cada categoría tiene nombre, descripción, visibilidad (público/privado) y contiene una colección de servicios. Sirven para organizar el booking y los reportes.

### Flujos
1. Al abrir la tab Categorías se carga `GET services/categories`.
2. Cada categoría se muestra como `CardDropdown` con los servicios dentro (`CategoriesCard`).
3. Al click en un servicio dentro de la categoría navega a `/services/view/:id` o `/services/combo/view/:id` (si tiene `service_combo = 1`).
4. Opciones por categoría (menú dropdown):
   - View — abre modal (`CentralModalOptions`) con detalles.
   - Update — navega a `/services/categories/edit/:id`.
   - Delete — abre `CentralModal` de confirmación → `DELETE services/categories/:id`.
5. La categoría especial `Uncategorized` solo permite view.
6. Creación/edición: formulario con `nombre`, `descripción` y `switch de visibilidad`. `POST /services/categories` (crear) o `PUT /services/categories/:id` (editar). Redirige a `/services`.

**Flujos alternativos / edge cases**
- Filtro por sucursal (comentado en el código, pero llama `services/categories/filterByLocation`).
- Búsqueda por nombre, id o descripción.
- Empty state con CTA para crear la primera categoría.

### Roles con acceso
- `view`/`create`/`update`/`delete` en `app.permissions["services/categories"]`.

### Sub-funcionalidades / acciones
- Ver categoría (modal).
- Crear/editar categoría (formulario dedicado).
- Eliminar categoría (excepto Uncategorized).
- Reordenar categorías: ver [[Categories Booking Lineup]].
- Navegar a servicios individuales desde cada card.

---

## Técnico

### Componentes
- `src/components/Migrar/screens/Services/ServicesCategories/ServicesCategories.jsx` — listado + modal view.
- `src/components/Migrar/screens/Services/ServicesCategories/ServicesCategoriesForms.jsx` — form create/edit.
- `src/components/atoms/Cards/DropdownCard/CardDropdown.jsx` — card colapsable por categoría.
- `src/components/atoms/Cards/Categories/CategoriesCard.jsx` — card por servicio dentro de la categoría.
- `src/components/atoms/CentralModalOptions/CentralModalOptions.jsx` — modal de detalles.
- `src/components/atoms/CentralModal/CentralModal.jsx` — confirmación delete.
- `src/components/Migrar/HeaderScreen/HeaderEditScreen.jsx` — cabecera del form.
- Inputs: `InputTextValidate`, `InputSwitch`.

### Estado y contextos
- `useState`: `data`, `dataByid`, `selectedId`, `dataFilter`, `filterText`, `showView`, `openModal`, `locations`, `categories`, `options`, `showResult`, `formData`.
- `useContext(AppContext)` — `app.permissions`, `app.locationId`, `app.locations`, `app.profile`, `app.menus`.
- `react-hook-form` en el form (`servicecategory_visibility` default 1).

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| GET | `services/categories` | On mount listado | Cada categoría incluye array `services`. |
| GET | `services/categories/filterByLocation?location_id=` | Filtro (comentado en UI) | Devuelve categorías por sucursal. |
| GET | `services/categories/:id` | On mount edit | — |
| POST | `services/categories` | Crear | — |
| PUT | `services/categories/:id` | Editar | — |
| DELETE | `services/categories/:id` | Delete | Bloqueado para "Uncategorized". |

### Dependencias externas
- `react-hook-form`, `react-i18next`, MUI (Divider).

### Notas de implementación
- El filtro por sucursal está comentado en la UI pero el endpoint sigue disponible.
- Al crear/editar redirige a `/services` sin especificar screen — cae en la tab por defecto (Categorías).
- Enlaces cruzados: [[Services List]], [[Categories Booking Lineup]], [[Service Form]].
