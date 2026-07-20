# Services

Índice del módulo de servicios. Agrupa la gestión de servicios individuales, combos, categorías, recursos, activación por sucursal y ordenamiento (line up) que aparece en el booking online.

## Pantallas

- [[Services List]] — Listado principal `/services` con tabs Categorías, Servicios y Combos.
- [[Service Form]] — Crear/editar servicio individual (`/services/create`, `/services/edit/:id`).
- [[Service View]] — Detalle del servicio (`/services/view/:id`).
- [[Service Combos]] — Crear/editar/ver combos de servicios (`/services/combo/*`).
- [[Services Categories]] — Crear/editar categorías (`/services/categories`, `/services/categories/create`, `/services/categories/edit/:id`).
- [[Categories Booking Lineup]] — Orden de categorías dentro del booking (`/services/categories/booking/lineup`).
- [[Services Lineup]] — Orden de servicios y combos dentro del booking (`/services/lineup`, `/services/lineup/combo`).
- [[Resources]] — Recursos asociables a servicios (`/services/resources` + view/create/edit).
- [[Activate Service (Location)]] — Activar/desactivar servicios en la sucursal actual (`/services/location/activate-service`).

## Endpoints principales

| Recurso | Endpoint base |
|---------|---------------|
| Servicios | `services` |
| Servicios (combo) | `services-combo`, `app/service` |
| Categorías de servicios | `services/categories` |
| Line up categorías (booking) | `services/categories/booking_line_up` |
| Line up combos por sucursal | `services/lineup/combo/:locationId` |
| Activación de servicios por sucursal | `services/locations/active-service` (GET / PUT `.../:locationId`) |
| Filtro por sucursal | `services/services-locations/filter` |
| Recursos | `services/resources` |

## Permisos

Claves en `app.permissions`:
- `services` — CRUD principal (view/create/update/delete/active/inactive).
- `services/categories` — CRUD de categorías + `update` para reordenar (line up).
- `services/services-locations` — `update` para activar/desactivar servicios por sucursal.
- `services/resources` — CRUD de recursos.

## Notas

- Toda la UI depende del `AppContext` para saber si hay `locationId` (local admin vs business admin). Cuando no hay sucursal seleccionada (`locationId === ""`) los tabs cambian: aparece la pestaña "Locations" en formularios y desaparecen "Team"/"Advanced".
- El listado hace un GET simple si no hay sucursal, y `services/services-locations/filter` si se aplica un filtro de ubicación.
