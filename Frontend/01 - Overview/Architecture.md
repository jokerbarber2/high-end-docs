---
title: Architecture
tags: [barberlytics, frontend, overview, overview]
updated: 2026-07-20
type: overview
---
# Architecture

> How the Barberlytics web application is assembled: entry point, providers, router, theme, global loader and toasts.

## Route

`internal` — not navigable.

## Description

A **React 18** application built with **Create React App**. Bootstrapping happens in `src/index.js`, which mounts a `<RouterProvider>` from `react-router-dom` v6. The router (`src/router/Router.jsx`) defines several layout "shells": `Container` (a minimal layout with just `<Outlet/>` for public and authentication pages) and `App` (a full layout with aside, header, footer, loader and onboarding modals for the private area).

The private application wraps the entire UI in a hierarchy of context providers and utilities: `I18nextProvider` → `ToastContainer` → `AppContextProvider` → `CalendarContextProvider` → `LoaderContextProvider` → `LocalizationProvider` (MUI x-date-pickers with `AdapterMoment`) → `<Init/>` (UI shell).

## Text diagram

```
index.js
└─ RouterProvider (router)
   ├─ /authenticate/*        ─┐
   ├─ /change-number/:id      │
   ├─ /transaction-bill/:id   │
   ├─ /buy-subscription       │
   ├─ /payment-declined       │  → Container (I18nextProvider + Outlet, dark-mode)
   ├─ /payment-aproved        │
   ├─ /plans-subscription     │
   ├─ /download-app           │
   ├─ /terms/*               ─┘
   │
   └─ /                       → App
         ├─ I18nextProvider
         ├─ ToastContainer (react-toastify, top-center, autoClose 5s)
         ├─ AppContextProvider          (global user/company state)
         │  └─ CalendarContextProvider  (calendar state)
         │     └─ LoaderContextProvider (global loader)
         │        └─ LocalizationProvider (MUI x-date-pickers AdapterMoment)
         │           └─ Init (shell)
         │              ├─ Aside                 (side menu)
         │              ├─ MainHeader            (header + Firebase Messaging notifications)
         │              ├─ Loader                (global spinner, MUI CircularProgress)
         │              ├─ Outlet                (routed content)
         │              ├─ Footer
         │              ├─ OnboardingWidget      (floating widget)
         │              └─ OnboardingWelcomeModal
```

## Entry point

`src/index.js` imports the global CSS and mounts:

```js
root.render(<RouterProvider router={router} />);
```

Global CSS imported from `index.js`:

- `assets/css/Template.css`
- `assets/css/TemplateDark.css`
- `assets/css/fontawesome/css/all.min.css`
- `components/Migrar/assets/reset-styles.css`
- `components/Migrar/assets/barber-styles.css`

## Private root layout (`components/App.jsx`)

Body of the `App` component:

- Configures `moment.locale()` with the detected language (localStorage `language` or `navigator.language`) and customizes `monthsShort` for ES/EN.
- Initializes `i18next` inline (without `initReactI18next`), loading `translate/es/global.json` and `translate/en/global.json` under the `global` namespace.
- Initializes Firebase with `firebaseConfig` in a `useEffect` (idempotent).
- Renders the provider tree described above.
- Custom `CloseButton` for toasts based on a FontAwesome icon.

## Public root layout (`components/theme/Barberlytics/pages/Container.jsx`)

A minimalist layout for authentication, terms and subscription purchase routes. It only applies:

- `I18nextProvider` with the same inline `i18next` initialization.
- Dark-mode handling (localStorage `theme` or `prefers-color-scheme`).
- react-router-dom's `<Outlet/>`.

No `AppContext`, no global loader, no toaster — each public screen manages its own state.

## Private shell (`components/theme/Barberlytics/Init.jsx`)

Main responsibilities:

1. Reads credentials from `localStorage` (`user`, `token`, `profile`, `profiles`, `company`, `locations`, `locationId`, `timezone`, etc.) in `returnInitInfo()` and injects them into `AppContext`.
2. If there is no `token`/`user`, redirects to `/authenticate`.
3. Syncs `moment.locale()` with the current i18n language on every render.
4. Requests the menu with `POST /menu` (using `useFetch`) and processes the response into a `menu` tree plus a `permissions` map, both stored in `AppContext`.
5. Renders `<Aside>` (menu), `<MainHeader>`, the global `<Loader>` when `LoaderContext.loader === true`, `<Outlet/>` with the routed content, and `<Footer>`.
6. Handles responsive behavior (`mobile` toggle) and dark-mode (`html.className = "dark"` based on `localStorage.theme` or `prefers-color-scheme`).
7. Refreshes onboarding (`useOnboarding`) when `app.token`, `app.company`, `app.locationId` or `location.pathname` change — only for profiles 2 (Company) and 3 (Business).
8. Shows `OnboardingWidget` and `OnboardingWelcomeModal` based on localStorage flags (`onboarding_closed_<companyId>`, `onboarding_welcomed_<companyId>`).

## MUI theme

There is no `createTheme` or `ThemeProvider` in the tree. The app uses MUI's **default** theme in light mode; dark-mode is applied by changing the `<html>` class (`""` vs `"dark"`) and the CSS variables defined in `assets/css-generated/variables.css` (see `Design System.md`).

`LocalizationProvider dateAdapter={AdapterMoment}` provides the date adapter for `@mui/x-date-pickers`.

## Global toaster (`ToastContainer`)

Configured in `App.jsx`:

- `position="top-center"`
- `autoClose={5000}`
- `style={{ width: "100%" }}`
- Custom `closeButton` with a FontAwesome icon (`fa-xmark`).

Consumed in `handlerApp.jsx` via `showOk`, `showError`, `handlerResponse`.

## Global loader (`components/theme/Loader.jsx`)

A simple component that wraps MUI's `<CircularProgress/>` in a `<div className="loader">`. It is shown from `Init.jsx` when `LoaderContext.loader === true`. It is controlled from any component via `HandlerApp().setLoader(bool)`.

## Links

- See `[[Routing]]` for route details.
- See `[[Global State & Contexts]]` for the providers.
- See `[[Design System]]` for CSS variables.
- See `[[Firebase]]` for Firebase initialization.
