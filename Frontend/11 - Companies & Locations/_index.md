# Companies & Locations

Índice del módulo administrativo que agrupa las empresas (companies) y sus sucursales (locations). La empresa es la entidad legal/corporativa; cada empresa puede tener varias sucursales con datos independientes de dirección, idioma, moneda, zona horaria y galería.

## Pantallas

- [[Companies]] — Listado `/companies`.
- [[Company Form]] — Crear/editar empresa (`/companies/create`, `/companies/edit/:id`).
- [[Company View]] — Detalle empresa (`/companies/view/:id`).
- [[Locations]] — Listado de sucursales `/companies/locations`.
- [[Location Form]] — Crear/editar sucursal (`/companies/locations/create`, `/companies/locations/edit/:id`).
- [[Location View]] — Detalle sucursal (`/companies/locations/view/:id`).

## Endpoints principales

| Recurso | Endpoint base |
|---------|---------------|
| Empresas | `companies` |
| Sucursales | `companies/locations` |
| Params sucursal | `companies/locations/params` |
| Activar/desactivar sucursal | `companies/locations/:id/active`, `companies/locations/:id/inactive` |

## Permisos

Claves en `app.permissions`:
- `companies` — CRUD principal.
- `companies/locations` — CRUD sucursales + `active` para bloquear/habilitar.

## Notas

- La empresa se elige en el proceso de onboarding y afecta a todas las sucursales.
- Las sucursales alimentan el selector global de `app.locationId`, que gobierna la mayoría de los flujos operativos (servicios, productos, calendario, etc.).
- Cambiar el estado de una sucursal activa/inactiva se hace desde [[Location View]] con endpoint `PUT companies/locations/:id/(active|inactive)`.
