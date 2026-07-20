---
title: Tech Stack
tags: [barberlytics, frontend, overview, overview]
updated: 2026-07-20
type: overview
---
# Tech Stack

> Dependencies and libraries used by the Barberlytics web application.

## Route

`internal` — corresponds to `package.json`.

## Description

A **React 18** application built with **Create React App** (`react-scripts` 5.0.1). It relies on MUI for rich components, Bootstrap 5 (via `react-bootstrap` and utility classes) for layout, Recharts for dashboards, moment-timezone for date handling, i18next for internationalization, Firebase for real time (Firestore) and push (FCM), and `axios` for HTTP.

## Core

| Library | Version | Usage |
|----------|---------|-----|
| `react` / `react-dom` | ^18.2.0 | UI base. |
| `react-scripts` | 5.0.1 | Create React App (build, dev-server, test). |
| `react-router-dom` | ^6.6.1 | `createBrowserRouter` + `RouterProvider`, nested layouts with `<Outlet/>`. |
| `prop-types` | ^15.8.1 | Prop validation in some components. |
| `web-vitals` | ^2.1.4 | Metrics reporting (optional, in `reportWebVitals.js`). |

## UI / Styles

| Library | Version | Usage |
|----------|---------|-----|
| `@mui/material` | ^5.11.3 | Components (`CircularProgress`, `Switch`, `Skeleton`, `TextField`, etc.). Uses the default theme (no `createTheme`). |
| `@mui/icons-material` | ^5.11.0 | MUI icons. |
| `@mui/x-date-pickers` | ^6.3.1 | Date/Time pickers. Mounted with `AdapterMoment`. |
| `@emotion/react` / `@emotion/styled` | ^11.10.5 | MUI's CSS-in-JS runtime. |
| `styled-components` | ^6.1.8 | Targeted styling in widgets. |
| `react-bootstrap` | ^2.7.0 | Bootstrap components (dropdowns, modals) plus utility classes (`row`, `col-*`, `d-flex`, `dropdown`, `dropdown-menu`). |
| FontAwesome | local assets | Loaded from `assets/css/fontawesome/css/all.min.css` (`fa-regular fa-*` icons). |
| Custom CSS variables | `assets/css-generated/variables.css` | Design tokens `--light-*` and `--dark-*` (see `[[Design System]]`). |
| `style-dictionary` (devDep) | ^3.8.0 | Generates `variables.css` from `tokens/` (Amazon's Style Dictionary). |

## Forms / Inputs

| Library | Version | Usage |
|----------|---------|-----|
| `react-hook-form` | ^7.45.0 | Standard form handling (used in Login, VerifyOTP, and forms for all entities). |
| `react-input-mask` | ^2.0.4 | Input masks. |
| `react-mui-fileuploader` | ^0.5.2 | File upload with MUI UI. |
| `react-datepicker` | ^7.4.0 | Alternative date picker in some modules. |

## Tables and drag & drop

| Library | Version | Usage |
|----------|---------|-----|
| `react-data-table-component` | ^7.5.3 | Listing tables (all "Table"-type screens). See the `HandlerApp.tableRowEditProps` helper. |
| `@dnd-kit/core` `@dnd-kit/sortable` `@dnd-kit/modifiers` `@dnd-kit/utilities` | ^6/7/8 | Drag & drop (barber lineup, service ordering, dashboard widgets). |
| `sort-by`, `match-sorter` | | In-memory sorting/search utilities. |

## Dates / Timezone

| Library | Version | Usage |
|----------|---------|-----|
| `moment` | ^2.29.4 | Formatting. `es`/`en` locales loaded in `App.jsx`. |
| `moment-timezone` | ^0.5.48 | Timezone handling. The app default is `America/Bogota` (fallback in `AppContext`). |

## Charts

| Library | Version | Usage |
|----------|---------|-----|
| `recharts` | ^2.15.1 | Dashboard and widget charts. |

## Alerts / Toasts

| Library | Version | Usage |
|----------|---------|-----|
| `sweetalert2` | ^11.7.1 | Blocking confirmation modals (`Swal.fire`), critical errors, logout. |
| `react-toastify` | ^11.0.2 | Non-blocking notifications (`toast(...)`), used by `handlerApp.showOk/showError/handlerResponse`. `ToastContainer` mounted in `App.jsx`. |

## Internationalization

| Library | Version | Usage |
|----------|---------|-----|
| `i18next` | ^22.4.10 | i18n engine. Initialized inline in `App.jsx` and `Container.jsx` (without `initReactI18next`). |
| `react-i18next` | ^12.2.0 | `useTranslation('global')` hook. Single `global` namespace. |

## Backend / HTTP

| Library | Version | Usage |
|----------|---------|-----|
| `axios` | ^1.2.3 | HTTP client. Central instance in `hooks/useFecth.js` with `baseURL` = `env.urlBackend` and headers `Authorization`, `Profile`, `Company`, `Location`, `Timezone`. There are direct `axios.post` calls in `Login.jsx` and `VerifyOTP.jsx` (before a token is available). |

## Firebase

| Library | Version | Usage |
|----------|---------|-----|
| `firebase` | ^11.6.1 | `firebase/app` (init), `firebase/firestore` (real-time bookings/blocktimes via `onSnapshot`), `firebase/messaging` (FCM push), `firebase/auth` (`signInAnonymously` for Firestore access). **Firebase Phone Auth is not used**: the OTP travels through the app's own backend. |

## Storage

| Library | Version | Usage |
|----------|---------|-----|
| `localforage` | ^1.10.0 | Offline storage (declared — verify specific usage). |

## Editor

| Library | Version | Usage |
|----------|---------|-----|
| `ckeditor4-react` | ^4.3.0 | WYSIWYG editor for notification templates. |

## Onboarding UI

| Library | Version | Usage |
|----------|---------|-----|
| `driver.js` | ^1.4.0 | Interactive tours/guides. |

## Testing

| Library | Version | Usage |
|----------|---------|-----|
| `@testing-library/react` | ^13.4.0 | Unit tests. |
| `@testing-library/jest-dom` | ^5.16.5 | Extended matchers. |
| `@testing-library/user-event` | ^13.5.0 | User event simulation. |

## Scripts

```jsonc
{
  "start": "react-scripts start",
  "build": "react-scripts build",
  "test":  "react-scripts test",
  "eject": "react-scripts eject"
}
```

## Notes

- **No `initReactI18next`**: i18next initialization is done directly in `App.jsx` and `Container.jsx`; both duplicate the config. See `[[i18n]]`.
- **No MUI `ThemeProvider`**: the default theme is used. The look & feel comes from the `--light-*` and `--dark-*` CSS variables in `assets/css-generated/variables.css`.
- **Bootstrap classes** are used throughout the project (`row`, `col-md-*`, `d-flex`, `justify-content-*`, `dropdown`, etc.) without explicitly importing Bootstrap's CSS — they arrive via `react-bootstrap` or in-house stylesheets that replicate those classes (`BoldFramework.css`).
- **`handlerApp.encode/decode`** use `btoa(btoa(str))` — this is not real cryptography, only obfuscation.

## Links

- `[[Architecture]]`
- `[[Services Layer]]`
- `[[Design System]]`
- `[[Firebase]]`
