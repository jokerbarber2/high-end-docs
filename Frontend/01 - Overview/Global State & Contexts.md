---
title: Global State & Contexts
tags: [barberlytics, frontend, overview, overview]
updated: 2026-07-20
type: overview
---
# Global State & Contexts

> Three React contexts that hold the app's global state: `AppContext`, `LoaderContext`, `CalendarContext`.

## Route

`internal` — `src/context/`.

## Description

The app does **not** use Redux or Zustand: all global state is propagated through three `Context`s with `useState`, exposed as providers in `components/App.jsx` in the following order:

```
AppContextProvider
  └─ CalendarContextProvider
     └─ LoaderContextProvider
        └─ LocalizationProvider (MUI)
           └─ Init (shell)
```

`CalendarContext` depends on `AppContext` (it uses `app.timezone` to initialize the datetime).

## `AppContext` — `src/context/AppContext.jsx`

### Provides

An `app` object with the entire session and configuration of the logged-in user, plus `setApp` to mutate it.

### Initial state

```js
{
  permissions:           [],       // moduleAction map → array of permissions ["view","create",...]
  menus:                 [],
  language:              'EN',
  customerNotifications: '',
  currency:              'USD',
  country:               'US',
  formatHour:            12,       // 12 or 24
  timezone:              'America/Bogota',
  weekStart:             0,        // 0=Sunday, 1=Monday
  company:               null,     // company_id
  profile:               null,     // 1..7 (see User Profiles & Permissions)
  profiles:              [],       // array of profiles available to the user
  locations:             [],
  locationId:            null,
  userPhoto:             '',
  userFullname:          '',
  timeSlot:              30,       // minutes between calendar slots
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

Note that it **does not include `token`, full `userPhoto`, `startHour`, etc.** in the default, but `Init.jsx` hydrates them from `localStorage` on the first render via `returnInitInfo()`.

### Exposed setter

- `setApp(prev => ({...prev, ...changes}))`.

### Where it is initialized

- Declared in `AppContextProvider` (`components/App.jsx` wraps it).
- **Hydrated** in `components/theme/Barberlytics/Init.jsx#returnInitInfo()` reading:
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
  - `localStorage.endHour` (default `20:00`) — note that the context default is `18:00`, overridden to `20:00` from localStorage.
  - `localStorage.timeSlot` (default `30`)
- `permissions` is filled by processing the `POST /menu` response in `Init.processingMenu`.
- `onboarding` is filled via `useOnboarding().refresh()` (`GET /onboarding/status`) — only for profiles 2 and 3.

### Example consumers

- `components/organisms/Aside.jsx` → reads `app.permissions["<module>"]` to render each menu item.
- `hooks/useFecth.js` → reads `app.token`, `app.profile`, `app.company`, `app.locationId`, `app.timezone` to build the axios headers.
- `components/Migrar/HeaderScreen/DropdownProfile.jsx` → changes `app.profile` to switch profiles.
- `utils/handlerApp.jsx` → syncs `permissions` locally and uses `app.language`, `app.formatHour`, `app.currency` for formatting.
- `components/Migrar/screens/Calendar/*` → uses `app.profile` for role gates and `app.locationId` to filter queries.
- `hooks/useOnboarding.js` → updates `app.onboarding`.

## `LoaderContext` — `src/context/LoaderContext.jsx`

### Provides

- `loader` (boolean) — visibility of the global spinner.
- `setLoaderInner(bool)` — internal setter.

### Example consumers

- `components/theme/Barberlytics/Init.jsx` → renders `<Loader/>` when `loader === true`.
- `utils/handlerApp.jsx` → exposes `setLoader(v)` as a direct wrapper of `setLoaderInner`, so any component can control the spinner with `HandlerApp().setLoader(true)`.

### Usage pattern

```jsx
const handlerApp = HandlerApp();
handlerApp.setLoader(true);
api.get("/x").then(...).finally(() => handlerApp.setLoader(false));
```

## `CalendarContext` — `src/context/CalendarContext.jsx`

### Provides

A `calendar` object + `setCalendar` with the state of the calendar/appointments screen.

### Initial state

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

The context value is memoized with `useMemo(() => ({calendar, setCalendar}), [calendar, setCalendar])` to avoid unnecessary re-renders in consumers.

### Example consumers

- `components/Migrar/screens/Calendar/CalendarScreen.jsx` — hydrates `barberSelected`, `view`, `date`, `team`.
- `components/Migrar/screens/Calendar/CalendarTeam.jsx` / `CalendarBarber.jsx` / `Month.jsx` — read `view`, `date`, `team`.
- Other dashboard widgets that depend on the selected barber.

### Dependencies

Consumes `AppContext` (for `app.timezone` in the initial `datetime`/`date`). The context must sit **below** `AppContext` in the tree (as it is in `App.jsx`).

## General pattern

- There is no `useReducer`; they all use `useState`.
- No context persists automatically to `localStorage` — persistence is done from the consumers (for example, `DropdownProfile.jsx` saves `profile` to `localStorage` at the same time it calls `setApp`).
- Hydration from `localStorage` into `AppContext` happens once, in `Init.jsx`, on mount.
- `permissions` lives inside `app.permissions` (not as its own context).

## Notes / findings

- `AppContext` does not include `token` in the default even though `Init` hydrates it — this can be confusing when reading the code. It would be more consistent to include it (`token: null`) in the default.
- The context's default `endHour` (`"18:00"`) differs from the hydrate default (`"20:00"`). This causes a "flash" if the user does not yet have `endHour` in localStorage.
- There is no domain separation: everything fits into `AppContext`. As the app grows, consider splitting session/config/onboarding into separate contexts or migrating to Zustand/Redux Toolkit.

## Links

- `[[Architecture]]`
- `[[Services Layer]]`
- `[[User Profiles & Permissions]]`
