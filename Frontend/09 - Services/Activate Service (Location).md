# Activate Service (Location)

## Ruta

`/services/location/activate-service`

## Funcional

### Descripción
Pantalla para activar o desactivar servicios existentes en la sucursal actual (`app.locationId`). Presenta un listado con switch por cada servicio.

### Flujos
1. Se ejecuta `GET services/locations/active-service` que devuelve todos los servicios con `service_active_in_location` para la sucursal en contexto.
2. Se construye el estado local `serviceStatus` con los que actualmente están activos.
3. El usuario alterna switches; el estado se actualiza en memoria.
4. Save envía `PUT services/locations/active-service/:locationId` con `{services: [{service_id, servicelocation_id}, ...]}` (solo los activos) y redirige a `/services` (`state.screen = 1`).
5. `HeaderEditScreen` permite cancelar con modal de confirmación.

**Flujos alternativos / edge cases**
- Empty state: si no hay servicios muestra `EmptyState` con CTA para crear un servicio.
- La pantalla se recarga automáticamente ante cambios de `app.locationId`.

### Roles con acceso
- Aparece como acción en el header de [[Services List]] solo si `app.permissions["services/services-locations"]` incluye `update` y hay `locationId`.

### Sub-funcionalidades / acciones
- Switch por servicio.
- Guardar/Cancelar.

---

## Técnico

### Componentes
- `src/components/Migrar/screens/Services/ServicesActive/ServicesActivateForm.jsx` — pantalla.
- `src/components/Migrar/HeaderScreen/HeaderEditScreen.jsx` — cabecera + modal.
- `src/components/CardWithSwitch/CardWithSwitch.jsx` — card con switch por servicio.
- `src/components/Migrar/componentes/emptyState/EmptyState.jsx`.

### Estado y contextos
- `useState`: `data`, `serviceStatus`, `showResult`.
- `useContext(AppContext)` — `app.locationId`.
- Hooks: `useFetch`, `HandlerApp`, `react-hook-form` (aunque solo se usa `handleSubmit`).

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| GET | `services/locations/active-service` | On mount / cambio de sucursal | Devuelve todos los servicios con estado por sucursal. |
| PUT | `services/locations/active-service/:locationId` | Al guardar | Body `{services: [{service_id, servicelocation_id}]}` — solo los activos. |

### Dependencias externas
- `react-i18next`, `react-hook-form`.

### Notas de implementación
- Envía solo los IDs de los servicios que quedan activos; el backend infiere los inactivos por omisión.
- Enlaces cruzados: [[Services List]], [[Service Form]] (para crear servicios).
