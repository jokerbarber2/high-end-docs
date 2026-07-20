# Tech Stack

> Dependencias y librerías que usa la aplicación web de Barberlytics.

## Ruta

`interno` — corresponde a `package.json`.

## Descripción

Aplicación **React 18** creada con **Create React App** (`react-scripts` 5.0.1). Se apoya en MUI para componentes ricos, Bootstrap 5 (vía `react-bootstrap` y clases utilitarias) para layout, Recharts para dashboards, moment-timezone para manejo de fechas, i18next para internacionalización, Firebase para tiempo real (Firestore) y push (FCM), y `axios` para HTTP.

## Core

| Librería | Versión | Uso |
|----------|---------|-----|
| `react` / `react-dom` | ^18.2.0 | Base de la UI. |
| `react-scripts` | 5.0.1 | Create React App (build, dev-server, test). |
| `react-router-dom` | ^6.6.1 | `createBrowserRouter` + `RouterProvider`, layouts anidados con `<Outlet/>`. |
| `prop-types` | ^15.8.1 | Validación de props en algunos componentes. |
| `web-vitals` | ^2.1.4 | Reporte de métricas (opcional, en `reportWebVitals.js`). |

## UI / Estilos

| Librería | Versión | Uso |
|----------|---------|-----|
| `@mui/material` | ^5.11.3 | Componentes (`CircularProgress`, `Switch`, `Skeleton`, `TextField`, etc.). Usa tema default (sin `createTheme`). |
| `@mui/icons-material` | ^5.11.0 | Iconos MUI. |
| `@mui/x-date-pickers` | ^6.3.1 | Date/Time pickers. Se monta con `AdapterMoment`. |
| `@emotion/react` / `@emotion/styled` | ^11.10.5 | Runtime CSS-in-JS de MUI. |
| `styled-components` | ^6.1.8 | Estilos puntuales en widgets. |
| `react-bootstrap` | ^2.7.0 | Componentes Bootstrap (dropdowns, modals) además de clases utilitarias (`row`, `col-*`, `d-flex`, `dropdown`, `dropdown-menu`). |
| FontAwesome | assets locales | Se cargan desde `assets/css/fontawesome/css/all.min.css` (iconos `fa-regular fa-*`). |
| Variables CSS custom | `assets/css-generated/variables.css` | Design tokens `--light-*` y `--dark-*` (ver `[[Design System]]`). |
| `style-dictionary` (devDep) | ^3.8.0 | Genera `variables.css` a partir de `tokens/` (Style Dictionary de Amazon). |

## Formularios / Inputs

| Librería | Versión | Uso |
|----------|---------|-----|
| `react-hook-form` | ^7.45.0 | Manejo estándar de formularios (usado en Login, VerifyOTP, forms de todas las entidades). |
| `react-input-mask` | ^2.0.4 | Máscaras de input. |
| `react-mui-fileuploader` | ^0.5.2 | Upload de archivos con UI MUI. |
| `react-datepicker` | ^7.4.0 | Date picker alternativo en algunos módulos. |

## Tablas y drag & drop

| Librería | Versión | Uso |
|----------|---------|-----|
| `react-data-table-component` | ^7.5.3 | Tablas de listados (todas las pantallas tipo "Table"). Ver helper `HandlerApp.tableRowEditProps`. |
| `@dnd-kit/core` `@dnd-kit/sortable` `@dnd-kit/modifiers` `@dnd-kit/utilities` | ^6/7/8 | Drag & drop (lineup de barberos, orden de servicios, dashboard widgets). |
| `sort-by`, `match-sorter` | | Utilidades de ordenamiento/búsqueda en memoria. |

## Fechas / Timezone

| Librería | Versión | Uso |
|----------|---------|-----|
| `moment` | ^2.29.4 | Formateo. Locales `es`/`en` cargadas en `App.jsx`. |
| `moment-timezone` | ^0.5.48 | Manejo de zona horaria. El default de la app es `America/Bogota` (fallback en `AppContext`). |

## Charts

| Librería | Versión | Uso |
|----------|---------|-----|
| `recharts` | ^2.15.1 | Charts del Dashboard y widgets. |

## Alertas / Toasts

| Librería | Versión | Uso |
|----------|---------|-----|
| `sweetalert2` | ^11.7.1 | Modales de confirmación bloqueantes (`Swal.fire`), errores críticos, logout. |
| `react-toastify` | ^11.0.2 | Notificaciones no bloqueantes (`toast(...)`), usadas por `handlerApp.showOk/showError/handlerResponse`. `ToastContainer` montado en `App.jsx`. |

## Internacionalización

| Librería | Versión | Uso |
|----------|---------|-----|
| `i18next` | ^22.4.10 | Motor i18n. Se inicializa inline en `App.jsx` y `Container.jsx` (sin `initReactI18next`). |
| `react-i18next` | ^12.2.0 | Hook `useTranslation('global')`. Namespace único `global`. |

## Backend / HTTP

| Librería | Versión | Uso |
|----------|---------|-----|
| `axios` | ^1.2.3 | Cliente HTTP. Instancia central en `hooks/useFecth.js` con `baseURL` = `env.urlBackend` y headers `Authorization`, `Profile`, `Company`, `Location`, `Timezone`. Existen llamadas directas con `axios.post` en `Login.jsx` y `VerifyOTP.jsx` (previo a tener token). |

## Firebase

| Librería | Versión | Uso |
|----------|---------|-----|
| `firebase` | ^11.6.1 | `firebase/app` (init), `firebase/firestore` (bookings/blocktimes en tiempo real vía `onSnapshot`), `firebase/messaging` (FCM push), `firebase/auth` (`signInAnonymously` para acceso a Firestore). **No se usa Firebase Phone Auth**: la OTP viaja por el backend propio. |

## Storage

| Librería | Versión | Uso |
|----------|---------|-----|
| `localforage` | ^1.10.0 | Almacenamiento offline (declarada — verificar uso puntual). |

## Editor

| Librería | Versión | Uso |
|----------|---------|-----|
| `ckeditor4-react` | ^4.3.0 | Editor WYSIWYG para plantillas de notificaciones. |

## Onboarding UI

| Librería | Versión | Uso |
|----------|---------|-----|
| `driver.js` | ^1.4.0 | Tours/guías interactivas. |

## Testing

| Librería | Versión | Uso |
|----------|---------|-----|
| `@testing-library/react` | ^13.4.0 | Tests unitarios. |
| `@testing-library/jest-dom` | ^5.16.5 | Matchers extendidos. |
| `@testing-library/user-event` | ^13.5.0 | Simulación de eventos de usuario. |

## Scripts

```jsonc
{
  "start": "react-scripts start",
  "build": "react-scripts build",
  "test":  "react-scripts test",
  "eject": "react-scripts eject"
}
```

## Notas

- **Sin `initReactI18next`**: la inicialización de i18next se hace directa en `App.jsx` y `Container.jsx`; ambos duplican la config. Ver `[[i18n]]`.
- **Sin `ThemeProvider` de MUI**: se usa el tema default. El look & feel proviene de las variables CSS `--light-*` y `--dark-*` en `assets/css-generated/variables.css`.
- **Bootstrap classes** se usan por todo el proyecto (`row`, `col-md-*`, `d-flex`, `justify-content-*`, `dropdown`, etc.) sin importar el CSS de Bootstrap explícitamente — llegan a través de `react-bootstrap` o hojas propias que replican esas clases (`BoldFramework.css`).
- **`handlerApp.encode/decode`** usan `btoa(btoa(str))` — no es criptografía real, solo ofuscación.

## Enlaces

- `[[Architecture]]`
- `[[Services Layer]]`
- `[[Design System]]`
- `[[Firebase]]`
