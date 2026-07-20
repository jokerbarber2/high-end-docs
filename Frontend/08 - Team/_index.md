# Team

Índice del módulo Team de Barberlytics. Cubre gestión de barberos (comisión y renta), managers/receptionistas, niveles, horarios, lineups (walk-in/online y booking), activación por ubicación y notificaciones del equipo.

## Pantallas

- [[Barbers List]] — `/team/barbers` con tabs internas Barbers, Levels, Working Hours y (si tiene permiso) Managers.
- [[Barber Commission Form]] — Creación/edición de barbero por comisión (`/team/barbers/create/commission`, `/team/barbers/edit/commission/:id`).
- [[Barber Rent Form]] — Creación/edición de barbero por renta (`/team/barbers/create/rent`, `/team/barbers/edit/rent/:id`).
- [[Barber View]] — Detalle del barbero con tabs (`/team/barbers/view/:type/:id`).
- [[Managers & Receptionists]] — CRUD y vista de perfiles administrativos: business/owner (`3`), local admin (`4`), receptionist (`7`).
- [[Users]] — `/team/users` listado alterno de miembros del equipo (todos los perfiles).
- [[Barber Users (permissions & services)]] — Vista/permisos/servicios de barbero desde `/team/usersbarber/*`.
- [[Barber Levels]] — CRUD de niveles de barbero (`/team/barber-level`).
- [[Working Hours]] — Vista de horarios semanales del equipo (integrado como tab en Barbers List, sin ruta directa activa).
- [[Barbers Lineup]] — Orden de barberos para walk-in y online (`/team/barbers/lineup`).
- [[Booking Lineup]] — Orden de asignación de citas online (`/team/booking/lineup`) con tabs Barber y Level.
- [[Team Activate]] — Activar/desactivar miembros por ubicación (`/team/activate`) con tabs Barbers y Managers.
- [[Barber Notifications]] — Preferencias de notificaciones del barbero (`/notificaciones/barbers/...`).

## Perfiles (`app.profile`)

| ID | Perfil | Descripción |
|----|--------|-------------|
| 1 | Super Admin (Barberlytics) | Acceso total al sistema. |
| 2 | Reservado | — |
| 3 | Owner / Business | Dueño de negocio (multi-ubicación). |
| 4 | Local Admin / Manager | Administra una ubicación. |
| 5 | Barber Commission | Barbero por comisión. |
| 6 | Barber Rent | Barbero por renta (self-employed). |
| 7 | Receptionist / Front Desk | Recepcionista. |
| 8 | (Barber genérico) | — |

## Endpoints principales

| Recurso | Endpoint base |
|---------|---------------|
| Team CRUD | `app/team` (POST/PUT), `team/barbers`, `team/managers` |
| Barber user | `team/usersbarber` |
| Niveles | `team/barber-level` |
| Users | `team/users` |
| Schedule | `team/schedule` |
| Lineup walkin/online | `team/barbers/lineup/walkin-online` |
| Lineup booking | `team/booking/lineup` |
| Notificaciones barbero | `team/usersnotifications` |
| Activate | `team/barbers/*/active`, `*/inactive` |
| Delete | `team/barbers/delele-users`, `team/managers/delete-users` |

## Permisos

Claves usadas en `app.permissions`:
- `team/barbers` — CRUD de barberos.
- `team/managers` — CRUD de managers/receptionistas.
- `team/levels` — CRUD de niveles.
- `team/users` — listado alterno de usuarios.
- `team/barbers/lineup` — walk-in/online lineup.
- `team/barbers/lineup/walkin-online` — booking lineup.
