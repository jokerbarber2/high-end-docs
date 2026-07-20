# Calendar & Appointments

Gestión del calendario de la barbería, creación y visualización de appointments, búsqueda, checkout y flow de booking público.

## Contenido

- [[Calendar]] — pantalla principal `/calendar` con vistas day / agenda / month, calendario individual y de equipo.
- [[Search Appointment]] — pantalla de búsqueda rápida de appointments actuales.
- [[Checkout Appointment]] — flow de cobro de una cita completada.
- [[Customer Appointment Detail]] — vista de detalle de una cita desde el perfil del cliente.
- [[Booking (public)]] — stub del booking público (`/booking`).

## Endpoints principales

| Verbo | Ruta | Uso |
|-------|------|-----|
| GET | `/calendar` | Data del calendario para un barbero / equipo. |
| GET | `/calendar/month`, `/calendar/month/team` | Data agregada por mes. |
| GET | `/calendar/month/:userId` | Data mensual de un barbero. |
| GET | `/calendar/:bookingId` | Detalle de una appointment (via CalendarViewAppointment). |
| GET | `/agenda` | Lista paginada de appointments. |
| GET | `/booking/current-appointments` | Todos los appointments actuales para el search. |
| PUT | `/booking/:id` | Actualizar (drag-and-drop, cambio de estado). |
| GET | `/customers/:appointmentId/appointments/detail` | Detalle desde el customer. |
| GET | `/bills/:id` | Detalle de bill (checkout). |

## Roles con acceso

- Barbers/self-employed (5, 6): vista de solo su calendario (barber).
- Owner/Admin/Manager/Receptionist (1-4): vista de equipo por defecto.
