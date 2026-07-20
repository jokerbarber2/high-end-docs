# Categories Booking Lineup

## Ruta

`/services/categories/booking/lineup`

## Funcional

### Descripción
Pantalla que permite reordenar categorías de servicios y sus servicios internos vía drag & drop. Este orden es el que ve el cliente en el flujo de online booking.

### Flujos
1. Al entrar se carga `GET services/categories`, que devuelve categorías con sus servicios anidados.
2. Se renderiza un `DragAndDropChildren` con las categorías como items padre y los servicios como hijos.
3. El usuario arrastra para reordenar categorías y servicios dentro de cada categoría.
4. Al pulsar Save se envía `PUT services/categories/booking_line_up` con el array actualizado.
5. Botón X abre un `CentralModal` de confirmación de cancelación.

**Flujos alternativos / edge cases**
- Sin datos no renderiza items (silencioso).
- Servicios movidos entre categorías: la UI acepta la operación (el hijo cambia de padre en el estado local).

### Roles con acceso
- Requiere `update` en `app.permissions["services/categories"]` para acceder desde el header de [[Services List]] (acción "Booking line up").

### Sub-funcionalidades / acciones
- Reordenar categorías (drag).
- Reordenar servicios dentro de una categoría (drag).
- Guardar / Cancelar.

---

## Técnico

### Componentes
- `src/components/Migrar/screens/Services/LineUp/BookingLineUpCategoriesScreen.jsx` — pantalla principal.
- `src/components/atoms/LineUp/DragAndDropChildren.jsx` — drag & drop jerárquico.
- `src/components/atoms/CentralModal/CentralModal.jsx` — confirmación de cancel.
- `src/components/atoms/Buttons/ButtonPrimary.jsx` / `ButtonOutline.jsx`.

### Estado y contextos
- `useState`: `data`, `optionsVisible`.
- Hooks: `useFetch` (`api.get`, `api.put`), `HandlerApp` (loader + toasts).

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| GET | `services/categories` | On mount | Categorías con servicios anidados. |
| PUT | `services/categories/booking_line_up` | Al guardar | Envía el array completo. |

### Dependencias externas
- `react-i18next`, MUI (`Divider`).

### Notas de implementación
- El componente tiene un comentario `TODO:AQUI VA UN NAVBAR` — el navbar dentro del stepper aún no está implementado.
- El endpoint usa snake_case en la ruta (`booking_line_up`).
- La pantalla comparte concepto con [[Services Lineup]] pero opera a nivel categorías.
- Enlaces cruzados: [[Services List]], [[Services Categories]], [[Services Lineup]].
