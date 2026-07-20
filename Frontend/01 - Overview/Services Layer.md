# Services Layer

> Capa de servicios / utilidades: cómo se consumen endpoints, helpers para toasts, alertas, formateo, permisos y acciones de tabla.

## Ruta

`interno` — `src/utils/handlerApp.jsx`, `src/hooks/*`.

## Descripción

La app no tiene un "service" clásico por dominio. En su lugar hay:

1. Un hook `useFetch` (archivo mal escrito como `useFecth.js`) que expone `get/post/put/deleteMethod` sobre `axios` con headers de sesión.
2. Un helper `HandlerApp` (`utils/handlerApp.jsx`) que encapsula alertas, toasts, formateo de fechas/moneda/porcentaje, permisos, generación de botones de acciones para tablas, y el control del loader global.
3. Hooks específicos: `useOnboarding` (progreso del onboarding), `useCalendarGetUpdateByAllBarbers` / `useCalendarGetUpdateByBarber` (suscripciones a Firestore).

## `hooks/useFecth.js` — cliente HTTP

**Nota**: el archivo se llama `useFecth.js` (typo histórico: falta la 'h'). El hook exportado se llama `useFetch`. Existen imports en todo el proyecto como `import { useFetch } from "../hooks/useFecth"`.

### API

```js
const api = useFetch();
const { get, post, put, deleteMethod, nav } = api;

api.get("url", params?);            // params se convierte a URLSearchParams
api.post("url", body, params?);
api.put("url", body, params?);
api.deleteMethod("url", body, params?);
```

### Instancia axios

- `baseURL = env.urlBackend` (ver `[[Environments]]`).
- Headers:
  - `Authorization: app.token`
  - `Profile: app.profile`
  - `Company: app.company`
  - `Location: app.locationId`
  - `Timezone: app.timezone` (fallback `America/Bogota`)

Los headers se leen de `AppContext` en cada llamada al hook — al cambiar de sucursal o perfil las siguientes requests salen actualizadas.

### Convención de respuesta

Todos los verbos revisan `response.data.success`:

- `success === true` → `resolve(response.data)`.
- `success === false` con `action === "closeSession"` → `logout()` (limpia `localStorage`, Swal "Session Expired", nav `/authenticate`).
- `success === false` con `code === "0001"` → Swal "Not permission", loader off, nav `/`.
- Cualquier otro `success === false` → `resolve(response.data)` (el consumidor decide).
- Error de red (`ERR_NETWORK`) → `reject({message: "Network Error"})`.
- Otro error → `reject(error.response.data)`.

### Patrón de consumo típico

```jsx
const api = useFetch();
const handlerApp = HandlerApp();

handlerApp.setLoader(true);
api.get("/customers")
    .then(response => {
        if (response.success) {
            setData(response.data);
        } else {
            handlerApp.handlerResponse(response); // toast warning con response.message
        }
    })
    .catch(error => handlerApp.showError(t(error.message)))
    .finally(() => handlerApp.setLoader(false));
```

## `utils/handlerApp.jsx` — helpers UI + utilidades

Fábrica: `const handlerApp = HandlerApp();` — es un **hook custom** aunque no lleva el prefijo `use` (llama internamente a `useContext`, `useState`, `useEffect`, `useTranslation`). **Debe llamarse en el top-level de un componente**.

### Helpers principales

#### Loader
- `setLoader(bool)` — wrapper de `LoaderContext.setLoaderInner`.

#### Alertas y toasts
- `handlerResponse(response)` — toast **warning** con `t(response.message)` (2s, icono `fa-circle-exclamation`).
- `showOk(response)` — toast **success** con `t(response.message)` (2s, icono `fa-circle-check`).
- `showError(msg = null)` — toast **error** con `msg` o `"An error has ocurred"` (2s, icono `fa-circle-xmark`).
- `showAlert(msg = null)` — `Swal.fire` icono `warning` con `msg` o `t("invalidOption")` (bloqueante).
- `showAlertLocation()` — `Swal.fire` pidiendo seleccionar sucursal (**mensaje hardcodeado en español**).

#### Ubicación / usuario
- `getLocation()` → `localStorage.getItem('locationId')`.
- `getUser()` → decodifica `numberInformation` de localStorage (útil en flow de OTP).
- `encode(str)` / `decode(str)` — `btoa(btoa(str))` / `atob(atob(str))`. Solo ofuscación, **no criptografía**.

#### Parsing de respuestas
- `getResult(data, key)` → parsea `data[0][key]` como JSON y devuelve un array `[{code, name}]`. Convierte claves numéricas a int.
- `getResultFromObject(data, key)` → igual pero devuelve el JSON parseado sin transformar.

#### Formateo
- `formatCurrency(value)` → `Intl.NumberFormat("en-US", { style:'currency', currency:'USD' })`. **Siempre USD**, no respeta `app.currency`.
- `formatPercent(value)` → `value.toFixed(2) + " %"`.
- `formatPercentRound(value)` → `Intl.NumberFormat percent` (value / 100).
- `getDate(date)` → `Date.toLocaleString("en-US", ...)`.
- `getFormatDate(date)` → `DD/MMM/YYYY` en `es-ES` o `en-EN` según i18n.
- `formatDateAndTime(value)` → `moment(value).locale(app.language).format("DD/MMM/YYYY - HH:mm")`.
- `formatDateShort(date)` → `Intl.DateTimeFormat` con weekday/day/month/year cortos.
- `getFormatDateMoment(date)` → `DD/MM/YYYY`.
- `formatTime(time)` → 12h o 24h según `app.formatHour`.
- `formatAppDate(date, withTime, hourFormat)` — formato oficial `DD/MMM/YYYY [hh:mm A|HH:mm]`. Autor: Vicente Bolivar.

#### Fechas / semana
- `DayOfWeek(n)` → nombre del día i18n (Sun..Sat).
- `DayOfWeekNumber(name)` → número (Monday=1..Sunday=7).
- `getDayName(n)` — `moment().day(n).format('dddd')`.
- `nextDay(date, setDate)` / `backDay(date, setDate)` — `moment.add ±1 day`.

#### Actions de tabla (permisos)
- `actions(row, permissions, prefix, action)` → renderiza botones inline (view/update/delete + toggle active/inactive). Los permisos vienen de `app.permissions[<module>]`, `prefix` es `"brand"` para leer `row["brand_id"]` y `row["brand_active"]`.
- `actions2(row, permissions, prefix, action)` → dropdown Bootstrap con view/update/delete.
- `actionsCustomers(row, permissions, prefix, action)` → variante que pasa `blocked` y `active` como args extra al handler.
- `customizedActions(icon, options[])` → dropdown genérico con array de `{name, icon, onClick}`.
- `tableRowEditProps(permissions, prefix, action)` — devuelve `{onRowClicked, highlightOnHover, pointerOnHover}` para `<DataTable/>` si el user tiene permiso `update`. Autor: Carlos Mendez.
- `returnDropDownActions(permissions, handler)` — **marcado como deprecado en el código**, no usar.

#### Otros
- `ChipCustomer(option)` — chip visual para tipos de cliente/estados de cita (NEW, RETENTION, CHURN, VIP, COMPLETE, PAID, COMING, CANCELLED, CHECKIN, SITTING, CHECKOUT, NO_SHOW, etc.).
- `ChipActive(option)` — chip active/inactive.
- `borderColumn(row)` — conditional style para `react-data-table-component`.
- `getStatusClass(status)` — mapea Missed/Complete/Comming/Rescheduled/Pending/Charge/Cancel a clases CSS.
- `filterData(data, formData)` — inicializa un form con defaults según los tipos de `formData`.
- `filterDataForm(data, form, setValue)` — carga valores en `react-hook-form` a partir de `data`, ignorando keys no presentes.
- `getFiltersFromData(data, key)` — genera opciones únicas `[{code, name, value}]` a partir de un array.
- `cardNumberMask(number)` — enmascara la tarjeta a `**** **** **** 1234`.
- `getBankAccount(account)` — retorna `**** **** **** 1234`.
- `getValuesForPayment(currency, amount)` — sugiere denominaciones para POS.
- `getLabelFromColor(hex)` / `getLabelFromHour(hh:mm)` — mapeos de tabla estática.
- `getRandom()` / `randomNumber()` — números al azar.

### Estado interno
- `permissions` local (`useState`), sincronizado con `app.permissions` via `useEffect(() => setPermissions(app.permissions), [app])`.

## `hooks/useOnboarding.js`

Hook que orquesta el estado del **onboarding** (primeros pasos del owner).

### API
- `refresh()` → `GET /onboarding/status`, actualiza `app.onboarding` (`loaded, steps, completed, currentStep, progress, percentage`). Sólo se ejecuta si `app.token`, `app.company` y `app.profile ∈ {2, 3}`. Usa un `useRef inFlight` para evitar dobles llamadas.
- `markComplete(key)` → `PUT /onboarding/step/${key}/complete` y refresca.
- `markUncomplete(key)` → `PUT /onboarding/step/${key}/uncomplete` y refresca.
- `resolveRoute(step)` → mapea `step.key` a una ruta del frontend:

  | `key` | Ruta |
  |-------|------|
  | `business_configured` | `/business-details/${app.company}` |
  | `schedule_configured` | `/team/barbers` |
  | `team_configured` | `/team/barbers` |
  | `services_created` | `/services` |
  | `payment_methods_configured` | `/settings/manage-payment` |
  | `first_booking` | `/calendar` |
  | otro | `step.route` o `/` |

- `resolveIcon(step)` → icono FontAwesome por `step.key`.
- `firstPendingStep()` → primer paso con `completed === false`.

### Consumidores
- `components/theme/Barberlytics/Init.jsx` — refresca en cada cambio de ruta/company/location.
- `components/organisms/OnboardingWidget/*` — muestra el progreso.
- `components/molecules/OnboardingWelcomeModal/*` — modal de bienvenida.

## `hooks/useCalendarUpdate.js`

Dos hooks para suscribirse **en tiempo real** a Firestore para el calendario. Prefijan las colecciones con `env.collectionFirebase` (`bookings_dev|staging|prod`).

### `useCalendarGetUpdateByAllBarbers(company, location, date)`

- Se suscribe (via `onSnapshot`) a la colección `${prefix}_bookings` con filtros `company_id`, `location_id` (si aplica) y `date`.
- Se suscribe a `${prefix}_blocktimes` con `company_id` y `end_date >= date`. Filtra en cliente por `date <= innerDate`.
- Retorna `{ bookingsRealTime, blockTimesRealTime }`.
- Limpia las suscripciones anteriores al remontar y en el cleanup.

### `useCalendarGetUpdateByBarber(company, location, date, barber)`

- Igual que el anterior pero añade `user_id == barber` en ambas queries.
- Nota: en block-times filtra `end_date >= date` y luego en cliente `date >= innerDate` (comparación distinta al hook `AllBarbers`, potencial inconsistencia).

## Patrón de consumo de endpoints (resumen)

1. En un componente de página:
   ```jsx
   const api        = useFetch();
   const handlerApp = HandlerApp();
   const [t]        = useTranslation("global");
   ```
2. Cargar datos:
   ```jsx
   useEffect(() => {
       handlerApp.setLoader(true);
       api.get("/<module>", { location: app.locationId })
           .then(r => r.success ? setData(r.data) : handlerApp.handlerResponse(r))
           .catch(e => handlerApp.showError(t(e.message)))
           .finally(() => handlerApp.setLoader(false));
   }, []);
   ```
3. Guardar:
   ```jsx
   api.post("/<module>", body)
      .then(r => r.success ? handlerApp.showOk(r) : handlerApp.handlerResponse(r))
      .catch(e => handlerApp.showError(t(e.message)));
   ```

## Notas / hallazgos

- **Typo en el nombre del archivo**: `useFecth.js` en lugar de `useFetch.js`. Está tan extendido que cambiarlo requeriría refactor global. Flaggeado por indicación explícita de Carlos.
- **`formatCurrency` siempre en USD**: ignora `app.currency`. Si se soportan más monedas revisar.
- **`showAlertLocation` mensaje hardcodeado en español** (`"Por favor seleccione una Sucursal..."`) — no pasa por i18n.
- El `HandlerApp` inicializa `useState` y `useEffect` cada vez que se llama — recordar llamarlo **una sola vez** en el top-level del componente, no dentro de callbacks.
- Diferencia sutil entre `useCalendarGetUpdateByAllBarbers` (`date <= innerDate`) y `useCalendarGetUpdateByBarber` (`date >= innerDate`) al filtrar block-times; verificar con el equipo de calendario si es intencional.

## Enlaces

- `[[Global State & Contexts]]`
- `[[Environments]]`
- `[[Firebase]]`
- `[[i18n]]`
