# Customer View (Tabs)

## Ruta

`/customers/:id`

## Funcional

### Descripción
Pantalla de detalle del cliente con navegación por pestañas. Concentra información 360°: overview con métricas y notas, perfil, historial de citas, métodos de pago y productos. Incluye acciones contextuales sobre el cliente (editar, bloquear, eliminar, crear cita, reportar actitud, agregar familiar).

### Flujos
1. Al entrar, se calculan las acciones disponibles según `app.permissions["customers"]`, `customers/knowns`, `customers/notes`, `calendar`.
2. Se pintan tabs: Overview, Profile, Appointments, Payment, Products. Cada tab es un componente independiente que carga sus datos.
3. Acciones desde el header (dropdown): Edit, Create note, Report attitude, Add family, Create appointment, Delete, Block/Unlock.
4. Modales:
   - `RightModal2` para crear nota (`BodyNoteModal`), bloquear/desbloquear (`BodyUnlockClientModal`) y crear cita (`ModalCreateAppointment`).
   - `CentralModal` para reportar actitud (`BodyReportAttitudModal`) y eliminar (`BodyInactiveClientModal`).
5. Estado `reload` se toggle para forzar recarga de tabs hijos cuando cambia block/active o se crea nota.

**Flujos alternativos / edge cases**
- Crear cita requiere `app.locationId`; si no está seleccionada muestra alerta `selectLocation`.
- Precarga en modal de cita: datos del cliente + barbero seleccionado del `CalendarContext` (solo si `app.profile === 5 || 6`).
- Botón atrás vuelve a `/customers`.

### Roles con acceso
Depende de permisos por endpoint:
- Editar: `customers.update`.
- Crear nota: `customers/notes.create`.
- Reportar actitud: `customers.update`.
- Agregar familiar: `customers/knowns.create`.
- Crear cita: `calendar.create`.
- Eliminar: `customers.delete`.
- Bloquear/desbloquear: `customers.active` o `customers.inactive`.

### Sub-funcionalidades / acciones (tabs)
- **Overview** (`CustomerOverviewView`) — resumen con `CardInfo`, notas, alergias, medicación, giftcards.
- **Profile** (`CustomerViewProfile`) — datos personales.
- **Appointments** (`CustomerAppointmentsViewScreen`) — historial de citas (navega a `AppointmentDetailScreen` en `/customer/appointments/:id/view/:appoinmentId`).
- **Payment** (`CustomerViewPaymentMethods`) — métodos de pago.
- **Products** (`CustomerViewProductsScreen`) — productos consumidos.

---

## Técnico

### Componentes
- `src/components/Migrar/screens/Customers/CustomerView/CustomersViewTabs.jsx` — orquestador de tabs y modales.
- `CustomerOverviewView.jsx`, `CustomerViewProfile.jsx`, `CustomerAppointmentsViewScreen.jsx`, `CustomerViewPaymentMethods.jsx`, `CustomerViewProductsScreen.jsx` — pantallas por tab.
- `AppointmentDetailScreen.jsx` — detalle de cita accesible desde tab Appointments.
- Modales body: `Notes/BodyNoteModal`, `Attitude/BodyReportActtitudModal`, `Block/BodyUnlockClientModal`, `ActiveAndDelete/BodyInactiveClientModal`.
- `atoms/Tabs/TabsNavigationsList` — navegación por tabs.
- `Migrar/HeaderScreen/HeaderViewScreen` — cabecera con dropdown de acciones y back.
- `Calendar/CreateAppointment/ModalCreateAppointment` — modal de creación de cita.

### Estado y contextos
- `useState`: `block`, `active`, `reload`, `options`, `modalOption`, `modalRightShow`, `modalCentralShow`, `openModalCreateAppointment`, `appointmentMode`, `appointmentData`, `closeInternCreateAppointment`, `cancelAction`, `modalProps`.
- `useContext`: `AppContext` (permissions, profile), `CalendarContext` (barberSelected).
- `useLocation` para leer `state.screen` (tab inicial) y `state.customerData` (precarga cita).
- `useParams` — `id`.

### Endpoints consumidos
El componente orquestador NO hace llamados directos; cada tab hijo consume sus propios endpoints, típicamente sobre `customers/:id/...`. La orquestación solo coordina permisos, modales y navegación. Cada modal body dispara su propia llamada (crear nota, reportar actitud, bloquear, eliminar).

### Dependencias externas
- `react-router-dom` (`useNavigate`, `useParams`, `useLocation`).
- Modales atoms internos.

### Notas de implementación
- Autor documentado en JSDoc: Victor Duran, 2025-01-21.
- `handleSubmit(id)` hace `formElement.requestSubmit()` para disparar submit de forms dentro de modales (por id de form).
- `handleSetBlock` propaga cambios de estado block entre tabs.
- Enlaces cruzados: [[Customers List]], [[Customer Notes]], [[Customer Family (Known)]], [[Customer Giftcards]], [[Customer Notifications]].
