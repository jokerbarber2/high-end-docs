# Services Lineup

## Ruta

`/services/lineup` — line up de servicios (booking).
`/services/lineup/combo` — line up de combos por sucursal.

## Funcional

### Descripción
Pantalla que permite a un administrador ordenar cómo aparecen las categorías y servicios/combos en el flujo de booking del cliente. Existen dos vistas: la general (`services/lineup`) que se centra en categorías + servicios de la sucursal actual, y la de combos (`services/lineup/combo`) que solo ordena combos de la sucursal.

### Flujos
**`/services/lineup` (`ServicesBookingLineUpTabs`)**
1. Redirige a `/services` si no hay `app.locationId`.
2. Muestra un tab único "Categorías" con `CategoriesLineUpScreen`.
3. `CategoriesLineUpScreen` carga `GET services/categories/line_up` (si no hay `dataForm` cacheado) y presenta un `DragAndDropChildren`.
4. Al pulsar Save envía `POST services/categories/booking_line_up` con el array y redirige a `/services`.

**`/services/lineup/combo` (`ServicesComboLineUp`)**
1. Requiere `app.locationId`. Si no hay, muestra alerta y no carga data.
2. Carga `GET services/lineup/combo/:locationId`.
3. Muestra `DragAndDrop` (flat) con los combos.
4. Save envía `PUT services/lineup/combo/:locationId` con la lista ordenada y redirige a `/services/lineup/combo`.

**Flujos alternativos / edge cases**
- La navegación entre las dos vistas está hardcoded en `ServicesComboLineUp` mediante `NavLink` a `/services/lineup` y `/services/lineup/combo`.
- El cancel navega a `/services`.

### Roles con acceso
- Requiere `update` en permisos relacionados a categorías/servicios y una sucursal seleccionada.

### Sub-funcionalidades / acciones
- Reordenar categorías con servicios anidados (line up general).
- Reordenar combos por sucursal.
- Cancelar / Guardar.

---

## Técnico

### Componentes
- `src/components/Migrar/screens/Services/LineUp/ServicesBookingLineUpTabs.jsx` — contenedor de tabs para `/services/lineup`.
- `src/components/Migrar/screens/Services/LineUp/CategoriesLineUpScreen.jsx` — subtab de categorías con drag & drop.
- `src/components/Migrar/screens/Services/LineUp/ServicesComboLineUp.jsx` — vista dedicada a combos.
- `src/components/Migrar/screens/Services/LineUp/ServicesLineUp.jsx` — variante alternativa (parece legacy).
- `src/components/atoms/LineUp/DragAndDropChildren.jsx` — drag & drop jerárquico.
- `src/utils/DragAndDrop.jsx` — drag & drop flat (usado por combos).
- `src/components/Migrar/HeaderScreen/HeaderEditScreen.jsx` — header + modal de cancel.

### Estado y contextos
- `useState`: `index`, `categoriesForm`, `data`.
- `useContext(AppContext)` — `app.locationId`.
- Hooks: `useFetch`, `HandlerApp`.

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| GET | `services/categories/line_up` | On mount tab categorías | Categorías con servicios anidados. |
| POST | `services/categories/booking_line_up` | Save categorías | Envía array actualizado. |
| GET | `services/lineup/combo/:locationId` | On mount vista combos | Devuelve combos de la sucursal. |
| PUT | `services/lineup/combo/:locationId` | Save combos | — |

### Dependencias externas
- `react-i18next`.

### Notas de implementación
- Existe cierta duplicación con [[Categories Booking Lineup]] (`/services/categories/booking/lineup`) que consume endpoints similares (`services/categories` GET + `services/categories/booking_line_up` PUT). El `ServicesBookingLineUpTabs` es la versión más nueva estilo wizard; la otra sigue un modelo antiguo.
- `ServicesComboLineUp` tiene un NavLink a `#` para categorías (deuda técnica), lo que sugiere que el flujo unificado aún se está construyendo.
- Enlaces cruzados: [[Services List]], [[Services Categories]], [[Categories Booking Lineup]], [[Service Combos]].
