# Barber Commission Form

## Rutas

- `/team/barbers/create/commission`
- `/team/barbers/edit/commission/:id`

## Funcional

### Descripción
Wizard multi-paso (`TeamFormTabs`) para crear/editar un barbero que trabaja por comisión (profile 5). Guarda el perfil, servicios que atiende, esquema de compensación (comisión), horario, permisos y opciones adicionales. Soporta el modo *dual profile* cuando el usuario también es owner/admin/receptionist con perfil de barbero.

### Sub-tabs (según `app.locationId`)
- **Con ubicación** (`app.locationId !== ""`):
  1. Profile
  2. Services
  3. Compensation
  4. Schedule
  5. Permissions
  6. Options
- **Sin ubicación** (multi-ubicación):
  1. Profile
  2. Locations (asignación de sucursales)
  3. Compensation
  4. Schedule
  5. Permissions
  6. Options

### Flujos
1. Al llegar por primera vez, `state.profile === 5`.
2. Cada tab pinta un formulario controlado; envía datos al padre vía `setDataForm`.
3. Al pulsar Continue: `setSendForm(random)` dispara submit interno del tab actual, el hijo valida y avanza `index`.
4. En el último tab, botón Save → `setSendData(true)` → `handleSubmitForm()` (POST) o `handleUpdateForm()` (PUT).
5. Body construido por `buildBodyRequest`:
   - `team_form`, `team_services_form` (con loc), `team_locations_form` (sin loc), `team_payment_form`, `team_schedule_form`, `team_permissions_barber_form`, `team_option_form`.
6. Éxito → navega a `/team/barbers` con `state: {screen: 0}`.

**Flujos alternativos / edge cases (dual profile)**
- Si el usuario acepta ser también manager/receptionist (`acceptDualProfile`), el flujo agrega tabs para el segundo perfil y `SelectBarberTypeScreen` selecciona commission o rent.
- El header cambia a `HeaderCreateDualProfile` con stepper de 2 pasos.

### Roles con acceso
- Requiere `app.permissions["team/barbers"].includes("create")` o `update`.

### Sub-funcionalidades / acciones
- Navegación por tabs (`TabsNavigationForm`).
- Cancelar con confirmación (`HeaderEditScreen`).
- Sub-forms independientes.

---

## Técnico

### Componentes
- `src/components/Migrar/screens/Team/TeamFormTabs.jsx` — orquestador.
- `Barbers/Forms/BarberProfileFormScreen.jsx` — perfil.
- `Barbers/Forms/BarbersServicesFormScreen.jsx` — servicios (con locationId).
- `Users/Form/UserLocationFormScreen.jsx` — locations (sin locationId).
- `Barbers/Forms/BarberCommissionCompensationForm.jsx` — comisión.
- `Users/Form/UserSheduleFormScreen.jsx` — horario.
- `Barbers/Forms/BarberCommissionPermissionFormScreen.jsx` — permisos.
- `Barbers/Forms/BarberOptionsFormScreen.jsx` — opciones.
- `Managers/Form/SelectBarberTypeScreen.jsx` — selector dual profile.
- `Barbers/Forms/BarberOwnerProfileFormScreen.jsx` — perfil owner-barber (dual).
- `HeaderCreateDualProfile.jsx` — cabecera con stepper (dual).
- `atoms/Tabs/TabsNavigationForm` — tabs con progreso.
- `Migrar/HeaderScreen/HeaderEditScreen`.

### Estado y contextos
- `useState`: `profile`, `actions`, `screens`, `index`, `maxIndex`, `maxIndexForm`, `sendForm`, `sendData`, `dualProfile*`, `barberType`, `managerProfile`, plus objetos de cada sub-form (`profileForm`, `compensationForm`, `scheduleForm`, `permissionsForm`, `servicesForm`, `optionsForm`, `locationForm`, `permissionsBarberForm`).
- `useContext(AppContext)` — `app.profile`, `app.locationId`.
- `useLocation` para `state.profile`, `state.screen`.
- `useParams` — `id`.

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| POST | `app/team` | Submit create | Cuerpo compuesto según flujo. |
| PUT | `app/team/:id` | Submit update | Igual estructura. |

Cada sub-form llama sus propios endpoints para catálogos (services, levels, países, etc.) y `GET` de detalles al editar.

### Dependencias externas
- `react-hook-form` en cada sub-form.
- `react-i18next`.

### Notas de implementación
- El componente `TeamFormTabs` mide más de 1500 líneas — usa switch por `profile` y `dualProfile` para elegir set de screens y actions. Considerar factorizar.
- El nombre del tab "compensation" cambia a "payments" si la URL contiene `rent` (`location.pathname.includes('rent')`).
- Enlaces cruzados: [[Barber Rent Form]], [[Managers & Receptionists]], [[Barber View]], [[Barbers List]].
