---
title: Services Layer
tags: [barberlytics, frontend, overview, overview]
updated: 2026-07-20
type: overview
---
# Services Layer

> Services / utilities layer: how endpoints are consumed, plus helpers for toasts, alerts, formatting, permissions and table actions.

## Route

`internal` — `src/utils/handlerApp.jsx`, `src/hooks/*`.

## Description

The app has no classic per-domain "service". Instead there is:

1. A `useFetch` hook (file misspelled as `useFecth.js`) that exposes `get/post/put/deleteMethod` over `axios` with session headers.
2. A `HandlerApp` helper (`utils/handlerApp.jsx`) that encapsulates alerts, toasts, date/currency/percent formatting, permissions, generation of table action buttons, and control of the global loader.
3. Specific hooks: `useOnboarding` (onboarding progress), `useCalendarGetUpdateByAllBarbers` / `useCalendarGetUpdateByBarber` (Firestore subscriptions).

## `hooks/useFecth.js` — HTTP client

**Note**: the file is named `useFecth.js` (historical typo: missing the 'h'). The exported hook is called `useFetch`. Imports throughout the project look like `import { useFetch } from "../hooks/useFecth"`.

### API

```js
const api = useFetch();
const { get, post, put, deleteMethod, nav } = api;

api.get("url", params?);            // params is converted to URLSearchParams
api.post("url", body, params?);
api.put("url", body, params?);
api.deleteMethod("url", body, params?);
```

### axios instance

- `baseURL = env.urlBackend` (see `[[Environments]]`).
- Headers:
  - `Authorization: app.token`
  - `Profile: app.profile`
  - `Company: app.company`
  - `Location: app.locationId`
  - `Timezone: app.timezone` (fallback `America/Bogota`)

The headers are read from `AppContext` on every call to the hook — when switching location or profile, subsequent requests go out with updated values.

### Response convention

Every verb checks `response.data.success`:

- `success === true` → `resolve(response.data)`.
- `success === false` with `action === "closeSession"` → `logout()` (clears `localStorage`, Swal "Session Expired", navigates to `/authenticate`).
- `success === false` with `code === "0001"` → Swal "Not permission", loader off, navigates to `/`.
- Any other `success === false` → `resolve(response.data)` (the consumer decides).
- Network error (`ERR_NETWORK`) → `reject({message: "Network Error"})`.
- Any other error → `reject(error.response.data)`.

### Typical consumption pattern

```jsx
const api = useFetch();
const handlerApp = HandlerApp();

handlerApp.setLoader(true);
api.get("/customers")
    .then(response => {
        if (response.success) {
            setData(response.data);
        } else {
            handlerApp.handlerResponse(response); // warning toast with response.message
        }
    })
    .catch(error => handlerApp.showError(t(error.message)))
    .finally(() => handlerApp.setLoader(false));
```

## `utils/handlerApp.jsx` — UI helpers + utilities

Factory: `const handlerApp = HandlerApp();` — it is a **custom hook** even though it lacks the `use` prefix (internally it calls `useContext`, `useState`, `useEffect`, `useTranslation`). **It must be called at the top level of a component.**

### Main helpers

#### Loader
- `setLoader(bool)` — wrapper for `LoaderContext.setLoaderInner`.

#### Alerts and toasts
- `handlerResponse(response)` — **warning** toast with `t(response.message)` (2s, `fa-circle-exclamation` icon).
- `showOk(response)` — **success** toast with `t(response.message)` (2s, `fa-circle-check` icon).
- `showError(msg = null)` — **error** toast with `msg` or `"An error has ocurred"` (2s, `fa-circle-xmark` icon).
- `showAlert(msg = null)` — `Swal.fire` with `warning` icon and `msg` or `t("invalidOption")` (blocking).
- `showAlertLocation()` — `Swal.fire` asking to select a location (**message hardcoded in Spanish**).

#### Location / user
- `getLocation()` → `localStorage.getItem('locationId')`.
- `getUser()` → decodes `numberInformation` from localStorage (useful in the OTP flow).
- `encode(str)` / `decode(str)` — `btoa(btoa(str))` / `atob(atob(str))`. Obfuscation only, **not cryptography**.

#### Response parsing
- `getResult(data, key)` → parses `data[0][key]` as JSON and returns an array `[{code, name}]`. Converts numeric keys to int.
- `getResultFromObject(data, key)` → same but returns the parsed JSON without transforming it.

#### Formatting
- `formatCurrency(value)` → `Intl.NumberFormat("en-US", { style:'currency', currency:'USD' })`. **Always USD**, does not respect `app.currency`.
- `formatPercent(value)` → `value.toFixed(2) + " %"`.
- `formatPercentRound(value)` → `Intl.NumberFormat percent` (value / 100).
- `getDate(date)` → `Date.toLocaleString("en-US", ...)`.
- `getFormatDate(date)` → `DD/MMM/YYYY` in `es-ES` or `en-EN` depending on i18n.
- `formatDateAndTime(value)` → `moment(value).locale(app.language).format("DD/MMM/YYYY - HH:mm")`.
- `formatDateShort(date)` → `Intl.DateTimeFormat` with short weekday/day/month/year.
- `getFormatDateMoment(date)` → `DD/MM/YYYY`.
- `formatTime(time)` → 12h or 24h depending on `app.formatHour`.
- `formatAppDate(date, withTime, hourFormat)` — official format `DD/MMM/YYYY [hh:mm A|HH:mm]`. Author: Vicente Bolivar.

#### Dates / week
- `DayOfWeek(n)` → i18n day name (Sun..Sat).
- `DayOfWeekNumber(name)` → number (Monday=1..Sunday=7).
- `getDayName(n)` — `moment().day(n).format('dddd')`.
- `nextDay(date, setDate)` / `backDay(date, setDate)` — `moment.add ±1 day`.

#### Table actions (permissions)
- `actions(row, permissions, prefix, action)` → renders inline buttons (view/update/delete + toggle active/inactive). Permissions come from `app.permissions[<module>]`; `prefix` is `"brand"` to read `row["brand_id"]` and `row["brand_active"]`.
- `actions2(row, permissions, prefix, action)` → Bootstrap dropdown with view/update/delete.
- `actionsCustomers(row, permissions, prefix, action)` → variant that passes `blocked` and `active` as extra args to the handler.
- `customizedActions(icon, options[])` → generic dropdown with an array of `{name, icon, onClick}`.
- `tableRowEditProps(permissions, prefix, action)` — returns `{onRowClicked, highlightOnHover, pointerOnHover}` for `<DataTable/>` if the user has the `update` permission. Author: Carlos Mendez.
- `returnDropDownActions(permissions, handler)` — **marked as deprecated in the code**, do not use.

#### Others
- `ChipCustomer(option)` — visual chip for customer types / appointment states (NEW, RETENTION, CHURN, VIP, COMPLETE, PAID, COMING, CANCELLED, CHECKIN, SITTING, CHECKOUT, NO_SHOW, etc.).
- `ChipActive(option)` — active/inactive chip.
- `borderColumn(row)` — conditional style for `react-data-table-component`.
- `getStatusClass(status)` — maps Missed/Complete/Comming/Rescheduled/Pending/Charge/Cancel to CSS classes.
- `filterData(data, formData)` — initializes a form with defaults based on the types in `formData`.
- `filterDataForm(data, form, setValue)` — loads values into `react-hook-form` from `data`, ignoring keys that are not present.
- `getFiltersFromData(data, key)` — generates unique options `[{code, name, value}]` from an array.
- `cardNumberMask(number)` — masks the card as `**** **** **** 1234`.
- `getBankAccount(account)` — returns `**** **** **** 1234`.
- `getValuesForPayment(currency, amount)` — suggests denominations for POS.
- `getLabelFromColor(hex)` / `getLabelFromHour(hh:mm)` — static-table mappings.
- `getRandom()` / `randomNumber()` — random numbers.

### Internal state
- Local `permissions` (`useState`), synced with `app.permissions` via `useEffect(() => setPermissions(app.permissions), [app])`.

## `hooks/useOnboarding.js`

A hook that orchestrates the **onboarding** state (the owner's first steps).

### API
- `refresh()` → `GET /onboarding/status`, updates `app.onboarding` (`loaded, steps, completed, currentStep, progress, percentage`). It only runs if `app.token`, `app.company` and `app.profile ∈ {2, 3}`. Uses a `useRef inFlight` to avoid double calls.
- `markComplete(key)` → `PUT /onboarding/step/${key}/complete` and refreshes.
- `markUncomplete(key)` → `PUT /onboarding/step/${key}/uncomplete` and refreshes.
- `resolveRoute(step)` → maps `step.key` to a frontend route:

  | `key` | Route |
  |-------|------|
  | `business_configured` | `/business-details/${app.company}` |
  | `schedule_configured` | `/team/barbers` |
  | `team_configured` | `/team/barbers` |
  | `services_created` | `/services` |
  | `payment_methods_configured` | `/settings/manage-payment` |
  | `first_booking` | `/calendar` |
  | other | `step.route` or `/` |

- `resolveIcon(step)` → FontAwesome icon by `step.key`.
- `firstPendingStep()` → the first step with `completed === false`.

### Consumers
- `components/theme/Barberlytics/Init.jsx` — refreshes on every route/company/location change.
- `components/organisms/OnboardingWidget/*` — shows the progress.
- `components/molecules/OnboardingWelcomeModal/*` — welcome modal.

## `hooks/useCalendarUpdate.js`

Two hooks to subscribe **in real time** to Firestore for the calendar. They prefix the collections with `env.collectionFirebase` (`bookings_dev|staging|prod`).

### `useCalendarGetUpdateByAllBarbers(company, location, date)`

- Subscribes (via `onSnapshot`) to the `${prefix}_bookings` collection with `company_id`, `location_id` (if applicable) and `date` filters.
- Subscribes to `${prefix}_blocktimes` with `company_id` and `end_date >= date`. Filters client-side by `date <= innerDate`.
- Returns `{ bookingsRealTime, blockTimesRealTime }`.
- Cleans up previous subscriptions on remount and in the cleanup.

### `useCalendarGetUpdateByBarber(company, location, date, barber)`

- Same as the previous one but adds `user_id == barber` to both queries.
- Note: for block-times it filters `end_date >= date` and then client-side `date >= innerDate` (a comparison different from the `AllBarbers` hook — potential inconsistency).

## Endpoint consumption pattern (summary)

1. In a page component:
   ```jsx
   const api        = useFetch();
   const handlerApp = HandlerApp();
   const [t]        = useTranslation("global");
   ```
2. Load data:
   ```jsx
   useEffect(() => {
       handlerApp.setLoader(true);
       api.get("/<module>", { location: app.locationId })
           .then(r => r.success ? setData(r.data) : handlerApp.handlerResponse(r))
           .catch(e => handlerApp.showError(t(e.message)))
           .finally(() => handlerApp.setLoader(false));
   }, []);
   ```
3. Save:
   ```jsx
   api.post("/<module>", body)
      .then(r => r.success ? handlerApp.showOk(r) : handlerApp.handlerResponse(r))
      .catch(e => handlerApp.showError(t(e.message)));
   ```

## Notes / findings

- **Typo in the file name**: `useFecth.js` instead of `useFetch.js`. It is so widespread that changing it would require a global refactor. Flagged explicitly by Carlos.
- **`formatCurrency` is always USD**: it ignores `app.currency`. Review if more currencies are supported.
- **`showAlertLocation` has a message hardcoded in Spanish** (`"Por favor seleccione una Sucursal..."`) — it does not go through i18n.
- `HandlerApp` initializes `useState` and `useEffect` every time it is called — remember to call it **only once** at the top level of the component, not inside callbacks.
- Subtle difference between `useCalendarGetUpdateByAllBarbers` (`date <= innerDate`) and `useCalendarGetUpdateByBarber` (`date >= innerDate`) when filtering block-times; check with the calendar team whether it is intentional.

## Links

- `[[Global State & Contexts]]`
- `[[Environments]]`
- `[[Firebase]]`
- `[[i18n]]`
