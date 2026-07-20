# Calendar

## Ruta

`/calendar` — pantalla principal de gestión de agenda.

## Funcional

### Descripción
Vista principal del calendario. Muestra los appointments y block-times de la barbería/barbero seleccionado en 3 vistas: `day` (columnas por barbero o individual), `agenda` (lista scrolleable), `month` (grilla mensual con nivel de ocupación por día). Permite crear appointments, walk-ins, quick sales, checkouts, block-times y ver la waitlist desde el header.

### Flujos
1. Al montar, `CalendarScreen` decide qué renderizar según `app.profile`: barberos (5, 6) → vista `barber` (solo su calendario); resto → vista `business` (equipo).
2. `HeaderCalendar` monta selector de miembro (`MemberSelect`), botones prev/next día, `InputCalendar` (date picker), dropdown de filtros y dropdown de acciones (crear cita, quick sale, walkin, checkout).
3. `calendar.view` (contexto) controla si se renderiza `CalendarBarber`, `CalendarTeam`, `Agenda` o `Month`.
4. En vista `day` con `calendar.userId` seteado → `CalendarBarber` (grilla horaria de un barbero).
5. En vista `day` con `calendar.userId === null` (equipo) → `CalendarTeam` (columnas de todos los barberos).
6. Real-time con hooks `useCalendarGetUpdateByBarber` / `useCalendarGetUpdateByAllBarbers` para refrescar tras cambios remotos.
7. Click en un appointment → abre `CalendarViewAppointment` en `RightModal2` con tabs (info, notes, history, payment).
8. Drag & drop de appointments → `PUT /booking/:id`.

**Flujos alternativos / edge cases**
- Cambio de perfil (via `DropdownProfile`): si pasa a barber, se setea `barberSelected` con datos de localStorage; si pasa a business, se resetea y se muestra la vista de equipo.
- `calendar.working === true`: muestra solo barberos que están trabajando en el turno actual.
- `endHour === '24:00'` o `'00:00'` se normaliza a `'23:59:59'` para el cálculo del `end` hour.
- Actualización automática cada 60s (`updateTime`) — si cambió el día natural y el usuario está en una fecha pasada, se autoactualiza a hoy.

### Roles con acceso
- **Owner** (1) — sí, vista team + barber.
- **Admin** (2) — sí.
- **Manager** (3) — sí.
- **Receptionist** (4) — sí.
- **Barber** (5) — sí, solo su propio calendario.
- **Barber self-employed** (6) — sí, solo su propio calendario.

Acciones específicas del header limitadas por permisos:
- `booking.create` → crear appointment, walkin, waitlist.
- `bills.create` → quick sale.
- `pos.view` → botón checkout.
- `team/barbers.view` → menu working hours.
- `calendar/blocktime.create` → crear bloques desde el menu del barbero.

### Sub-funcionalidades / acciones
- Cambio de vista (day / agenda / month).
- Cambio de fecha (botones prev/next o date picker).
- Selección de barbero / all team / working.
- Crear appointment (modal derecho `ModalCreateAppointment`).
- Crear walk-in (`BodyAddWalkingModal`).
- Crear quick sale (`BodyCheckoutQuickSaleModal`).
- Ver waitlist (`BodyWaitlistModal`) + agregar a waitlist (`ModalCreateWaitList`).
- Ver checkout pending (`BodyCheckoutListStatusModal`).
- Crear/ver block-time por barbero.
- Ver info del día en vista month (`BodyModalDayInformation`).

---

## Técnico

### Componentes
- `src/components/Migrar/screens/Calendar/CalendarScreen.jsx` — orquestador. Decide `render` (`barber` | `business`) y monta `HeaderCalendar` + una de las vistas.
- `src/components/Migrar/screens/Calendar/Headers/HeaderCalendar.jsx` — barra superior con selector de miembro, fecha, vista y menú de acciones (+ 6 modales laterales).
- `src/components/Migrar/screens/Calendar/CalendarBarber.jsx` — grilla horaria de un barbero (1075 líneas). Usa slot heights configurables, línea roja del "now", drag & drop, block-times.
- `src/components/Migrar/screens/Calendar/CalendarTeam.jsx` — grilla con columnas por barbero (1214 líneas). Distribuye eventos, ajusta ancho por barbero.
- `src/components/Migrar/screens/Calendar/Agenda.jsx` — lista paginada de appointments del día.
- `src/components/Migrar/screens/Calendar/Month.jsx` — grilla mensual con occupancy heatmap por día.
- `src/components/Migrar/screens/Calendar/CalendarViewAppointmentScreens/CalendarViewAppointment.jsx` — modal de detalle de appointment (tabs: info, notes, history, payment).
- `src/components/Migrar/screens/Calendar/CalendarViewDayInformation/BodyModalDayInformation.jsx` — info del día en vista month (tabs: appoinments, blocks, clients).
- `src/components/Migrar/screens/Calendar/CreateAppointment/ModalCreateAppointment.jsx` — flow de creación de appointment (multi-step).
- `src/components/Migrar/screens/Calendar/CreateAppointment/ModalConfirmAppointment.jsx` — confirmación final.
- `src/components/Migrar/screens/Calendar/CreateAppointment/ModalCreateWaitList.jsx` — creación de entrada de waitlist.
- `src/components/Migrar/screens/Calendar/CreateAppointment/ModalEditBarbers.jsx`, `ModalEditClients.jsx`, `ModalEditDateAndTime.jsx`, `ModalEditServices.jsx`, `ModalSelectClients.jsx` — sub-modales del flow.
- `src/components/Migrar/screens/Calendar/Modals/StatusAppointment.jsx`, `CancelAppointment.jsx`, `ValidationCodeCancelAppointment.jsx`, `ResultCancelAppointment.jsx` — cambio de estado y cancelación.
- `src/components/Migrar/screens/Calendar/components/Cards/Appointments/CardAppointment10/15/30/60.jsx` — cards de citas por duración.
- `src/components/Migrar/screens/Calendar/components/Blocks/CardBlocktime10/15/30/60.jsx` — cards de block-times.
- `src/components/Migrar/screens/Calendar/components/MemberSelect/MemberSelect.jsx` — dropdown de barberos.

### Estado y contextos
- `AppContext` — `profile`, `permissions`, `timezone`, `startHour`, `endHour`, `timeSlot`, `formatHour`, `locationId`, `company`.
- `CalendarContext` — `date`, `view` (day/agenda/month), `userId`, `barberSelected`, `working`, `team`, `reload`.
- Estado local abundante: modales visibles, dimensiones del canvas (`availableWidth`), posición de línea del reloj (`timelinePosition`), etc.
- Hooks propios:
  - `useCalendarGetUpdateByBarber(company, locationId, date, userId)`.
  - `useCalendarGetUpdateByAllBarbers(company, locationId, date)`.
  - `useFetch`.

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| GET | `/calendar` | Al cambiar `date`, `userId`, `locationId` | Query: `date`, `timezone`. Fetch principal de barbero/equipo. |
| GET | `/calendar/:bookingId` | Click en appointment | Detalle usado en `CalendarViewAppointment`. |
| PUT | `/booking/:id` | Drag & drop | Actualización de start/end/barber. |
| GET | `/calendar/month`, `/calendar/month/team`, `/calendar/month/:userId` | Vista month | Occupancy por día. |
| GET | `/agenda` | Vista agenda | Paginada. |

### Dependencias externas
- `moment-timezone` — manejo de horas y timezone.
- `react-i18next`.
- Cards MUI (`Divider`).
- Real-time backend (probablemente vía sockets o polling en `useCalendarUpdate`).

### Notas de implementación
- `CalendarBarber` y `CalendarTeam` son componentes muy grandes (>1000 líneas cada uno) que comparten mucha lógica de grilla — candidatos claros a refactor.
- El endpoint `/calendar` no está prefijado con `/dashboard` ni `/api` — la ruta es literal.
- `queryParamsBarber` en `Month.jsx` sólo envía `date` y `timezone` — no envía `locationId`, revisar si backend lo infiere del header `Location`.
- `console.log("AQUI ENTRO", calendar)` en `Month.jsx:44` — debug dejado en producción.
- Enlaces cruzados: [[Search Appointment]], [[Checkout Appointment]], [[Customer Appointment Detail]], [[Booking (public)]].
