# Global State & Contexts

> Tres contextos de React que sostienen el estado global de la app: `AppContext`, `LoaderContext`, `CalendarContext`.

## Ruta

`interno` — `src/context/`.

## Descripción

La app **no** usa Redux ni Zustand: todo el estado global se propaga por tres `Context` con `useState`, expuestos como providers en `components/App.jsx` en el siguiente orden:

```
AppContextProvider
  └─ CalendarContextProvider
     └─ LoaderContextProvider
        └─ LocalizationProvider (MUI)
           └─ Init (shell)
```

`CalendarContext` depende de `AppContext` (usa `app.timezone` para inicializar el datetime).

## `AppContext` — `src/context/AppContext.jsx`

### Provee

Un objeto `app` con toda la sesión y configuración del usuario logueado, más el `setApp` para mutarlo.

### Estado inicial

```js
{
  permissions:           [],       // mapa moduleAction → array de permisos ["view","create",...]
  menus:                 [],
  language:              'EN',
  customerNotifications: '',
  currency:              'USD',
  country:               'US',
  formatHour:            12,       // 12 o 24
  timezone:              'America/Bogota',
  weekStart:             0,        // 0=Domingo, 1=Lunes
  company:               null,     // company_id
  profile:               null,     // 1..7 (ver User Profiles & Permissions)
  profiles:              [],       // array de perfiles disponibles para el usuario
  locations:             [],
  locationId:            null,
  userPhoto:             '',
  userFullname:          '',
  timeSlot:              30,       // minutos entre slots del calendario
  startHour:             "08:00",
  endHour:               "18:00",
  onboarding: {
    loaded:      false,
    steps:       [],
    completed:   false,
    currentStep: 0,
    progress:    "0/0",
    percentage:  0
  },
  onboardingClosed: false
}
```

Notar que **no incluye `token`, `userPhoto` full, `startHour`, etc.** en el default, pero `Init.jsx` los hidrata desde `localStorage` en el primer render vía `returnInitInfo()`.

### Setter expuesto

- `setApp(prev => ({...prev, ...cambios}))`.

### Dónde se inicializa

- Se declara en `AppContextProvider` (`components/App.jsx` lo envuelve).
- Se **hidrata** en `components/theme/Barberlytics/Init.jsx#returnInitInfo()` leyendo:
  - `localStorage.user` → `userFullname`
  - `localStorage.token`
  - `localStorage.profiles` (JSON)
  - `localStorage.profile` (int)
  - `localStorage.locations` (JSON)
  - `localStorage.locationId` (int)
  - `localStorage.company` (int)
  - `localStorage.userPhoto`
  - `localStorage.currency` (default `"USD"`)
  - `localStorage.country` (default `"US"`)
  - `localStorage.formatHour` (default `12`)
  - `localStorage.timezone` (default `America/Bogota`)
  - `localStorage.weekStart` (default `0`)
  - `localStorage.customerNotifications` (default `"EN"`)
  - `localStorage.startHour` (default `08:00`)
  - `localStorage.endHour` (default `20:00`) — nota que el default del contexto es `18:00`, se pisa a `20:00` desde localStorage.
  - `localStorage.timeSlot` (default `30`)
- Los `permissions` se llenan al procesar la respuesta de `POST /menu` en `Init.processingMenu`.
- El `onboarding` se llena vía `useOnboarding().refresh()` (`GET /onboarding/status`) — sólo para perfiles 2 y 3.

### Ejemplos de consumidores

- `components/organisms/Aside.jsx` → lee `app.permissions["<module>"]` para pintar cada item del menú.
- `hooks/useFecth.js` → lee `app.token`, `app.profile`, `app.company`, `app.locationId`, `app.timezone` para armar headers de axios.
- `components/Migrar/HeaderScreen/DropdownProfile.jsx` → cambia `app.profile` para hacer switch de perfiles.
- `utils/handlerApp.jsx` → sincroniza `permissions` localmente y usa `app.language`, `app.formatHour`, `app.currency` para formateo.
- `components/Migrar/screens/Calendar/*` → usa `app.profile` para gates de rol y `app.locationId` para filtrar consultas.
- `hooks/useOnboarding.js` → actualiza `app.onboarding`.

## `LoaderContext` — `src/context/LoaderContext.jsx`

### Provee

- `loader` (boolean) — visibilidad del spinner global.
- `setLoaderInner(bool)` — setter interno.

### Ejemplos de consumidores

- `components/theme/Barberlytics/Init.jsx` → renderiza `<Loader/>` cuando `loader === true`.
- `utils/handlerApp.jsx` → expone `setLoader(v)` como wrapper directo de `setLoaderInner`, para que cualquier componente pueda controlar el spinner con `HandlerApp().setLoader(true)`.

### Patrón de uso

```jsx
const handlerApp = HandlerApp();
handlerApp.setLoader(true);
api.get("/x").then(...).finally(() => handlerApp.setLoader(false));
```

## `CalendarContext` — `src/context/CalendarContext.jsx`

### Provee

Objeto `calendar` + `setCalendar` con el estado del calendario/pantalla de citas.

### Estado inicial

```js
{
  userId:   null,
  datetime: moment.tz(app.timezone).format('YYYY-MM-DD HH:mm'),
  date:     moment.tz(app.timezone).format('YYYY-MM-DD'),
  view:     "day",   // "day" | "week" | "month" | ...
  barberSelected: {
      barber_fullname: "",
      user_photo:      "",
      user_id:         "",
      userbarber_type: ""      // "Commission" | "Rent"
  },
  team:    [],
  reload:  false,
  working: false
}
```

El valor del contexto se memoiza con `useMemo(() => ({calendar, setCalendar}), [calendar, setCalendar])` para evitar re-renders innecesarios en consumidores.

### Ejemplos de consumidores

- `components/Migrar/screens/Calendar/CalendarScreen.jsx` — hidrata `barberSelected`, `view`, `date`, `team`.
- `components/Migrar/screens/Calendar/CalendarTeam.jsx` / `CalendarBarber.jsx` / `Month.jsx` — leen `view`, `date`, `team`.
- Otros widgets del dashboard que dependen del barbero seleccionado.

### Dependencias

Consume `AppContext` (para `app.timezone` en el `datetime`/`date` inicial). El contexto debe ir **debajo** de `AppContext` en el árbol (así está en `App.jsx`).

## Patrón general

- No hay `useReducer`, todos usan `useState`.
- Ningún contexto persiste automáticamente en `localStorage` — la persistencia se hace desde los consumidores (por ejemplo `DropdownProfile.jsx` guarda `profile` en `localStorage` al mismo tiempo que hace `setApp`).
- La hidratación desde `localStorage` a `AppContext` ocurre una única vez en `Init.jsx` al montar.
- Los `permissions` viven dentro de `app.permissions` (no como contexto propio).

## Notas / hallazgos

- `AppContext` no incluye `token` en el default aunque `Init` lo hidrata — puede confundir al leer el código. Sería más consistente incluirlo (`token: null`) en el default.
- El default `endHour` del contexto (`"18:00"`) difiere del default del hydrate (`"20:00"`). Genera "flash" si el user no tiene aún endHour en localStorage.
- No hay separación por dominio: todo cabe en `AppContext`. Con la app creciendo, considerar dividir sesión/config/onboarding en contextos separados o migrar a Zustand/Redux Toolkit.

## Enlaces

- `[[Architecture]]`
- `[[Services Layer]]`
- `[[User Profiles & Permissions]]`
