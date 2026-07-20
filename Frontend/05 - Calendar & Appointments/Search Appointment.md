# Search Appointment

## Ruta

`/search-appointment` — buscador rápido de appointments.

## Funcional

### Descripción
Pantalla dedicada a buscar dentro de todos los appointments actuales (no cerrados/facturados) del negocio. La búsqueda filtra en frontend por nombre de cliente, servicio, barbero, teléfono o email.

### Flujos
1. Usuario abre `/search-appointment`.
2. Se ejecuta `GET /booking/current-appointments` — devuelve todos los appointments activos.
3. El usuario escribe en el input; `filteredAppointments` (`useMemo`) filtra la lista localmente por coincidencia parcial (case-insensitive) en `customer_fullname`, `service_name`, `barber_fullname`, `customer_phone`, `customer_email`.
4. Si hay resultados, se listan como `CardAppointment30`.
5. Click en un card → abre `RightModal2` con `StatusAppointment` para ver/cambiar el estado del appointment.
6. Sin resultados → `EmptyState` con imagen `noMatches`.

**Flujos alternativos / edge cases**
- Con `searchTerm` vacío no muestra nada (por diseño, evita listar todo).
- Botón "back" (`fa-arrow-left`) → `nav(-1)`.
- Al hacer clear del input (icono `cancel`), se limpia el término.
- Los modales de block-time están importados y ready para renderizar, pero no hay handler visible en el JSX para abrirlos desde esta pantalla — código muerto o preparado para feature futura.

### Roles con acceso
- Todos los perfiles autenticados (no hay checks de permission en el componente). El endpoint backend filtra por company/location.

### Sub-funcionalidades / acciones
- Búsqueda parcial multi-campo.
- Abrir `StatusAppointment` para cambiar estado, agregar notas, marcar como completed/no-show/cancel.
- Crear otro appointment (via `ModalCreateAppointment` con `initialData` — modo `create` o `createAnother`).

---

## Técnico

### Componentes
- `src/components/Migrar/screens/Calendar/SearchAppointment.jsx` (248 líneas).
- `src/components/Migrar/screens/Calendar/components/Cards/Appointments/CardAppointment30.jsx` — card de la fila.
- `src/components/Migrar/screens/Calendar/Modals/StatusAppointment.jsx` — modal de estado.
- `src/components/Migrar/screens/Calendar/CreateAppointment/ModalCreateAppointment.jsx` — creación (importado, no visible-driver evidente aquí).
- `src/components/atoms/Cards/Calendar/BodyViewBlockTimeModal.jsx`, `BodyCreateBlockTimeModal.jsx` — importados sin handler activo.
- `src/components/Migrar/componentes/emptyState/EmptyState.jsx` — empty state.

### Estado y contextos
- Estado local: `data`, `searchTerm`, `appointment`, `showResult`, `modalStatus`, `openModalCreateAppointment`, `modalBlockTimeCreate`, `modalBlockTimeView`, `selectedBlockId`, `barberId`, `appointmentMode`, `closeInternCreateAppointment`, `cancelAction`.
- Hooks: `useFetch`, `useTranslation`, `useNavigate`.
- No consume `AppContext` ni `CalendarContext` directamente.

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| GET | `/booking/current-appointments` | On mount | Devuelve todos los appointments actuales. |

### Dependencias externas
- `@mui/material` (Divider).
- `react-i18next`, `react-router-dom`.

### Notas de implementación
- Deuda técnica: los modales `BodyViewBlockTimeModal` y `BodyCreateBlockTimeModal` están importados y renderizados en el JSX (líneas 186-222), pero no hay eventos que los disparen desde esta pantalla. Código muerto o feature en preparación.
- `handleKeyDown` es un stub vacío (solo detecta `Enter` sin acción).
- Filtro 100% cliente — cuidado con listas grandes (>500 elementos podría degradar performance).
- Enlaces cruzados: [[Calendar]], [[Checkout Appointment]].
