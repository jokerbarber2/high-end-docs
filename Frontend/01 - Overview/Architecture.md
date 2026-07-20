# Arquitectura

> Cómo se ensambla la aplicación web de Barberlytics: entry point, providers, router, tema, loader global y toasts.

## Ruta

`interno` — no navegable.

## Descripción

Aplicación **React 18** creada con **Create React App**. El bootstrap ocurre en `src/index.js`, que monta un `<RouterProvider>` de `react-router-dom` v6. El router (`src/router/Router.jsx`) define varios "shells" de layout: `Container` (layout mínimo con solo `<Outlet/>` para páginas públicas y de autenticación) y `App` (layout completo con aside, header, footer, loader y modales de onboarding para el área privada).

La aplicación privada envuelve toda la UI con una jerarquía de providers de contexto y utilidades: `I18nextProvider` → `ToastContainer` → `AppContextProvider` → `CalendarContextProvider` → `LoaderContextProvider` → `LocalizationProvider` (MUI x-date-pickers con `AdapterMoment`) → `<Init/>` (shell UI).

## Diagrama textual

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
         ├─ AppContextProvider          (estado global del usuario/empresa)
         │  └─ CalendarContextProvider  (estado del calendario)
         │     └─ LoaderContextProvider (loader global)
         │        └─ LocalizationProvider (AdapterMoment de MUI x-date-pickers)
         │           └─ Init (shell)
         │              ├─ Aside                 (menú lateral)
         │              ├─ MainHeader            (header + notificaciones Firebase Messaging)
         │              ├─ Loader                (spinner global, CircularProgress de MUI)
         │              ├─ Outlet                (contenido enrutado)
         │              ├─ Footer
         │              ├─ OnboardingWidget      (widget flotante)
         │              └─ OnboardingWelcomeModal
```

## Entry point

`src/index.js` importa CSS globales y monta:

```js
root.render(<RouterProvider router={router} />);
```

CSS globales importados desde `index.js`:

- `assets/css/Template.css`
- `assets/css/TemplateDark.css`
- `assets/css/fontawesome/css/all.min.css`
- `components/Migrar/assets/reset-styles.css`
- `components/Migrar/assets/barber-styles.css`

## Layout raíz privado (`components/App.jsx`)

Cuerpo del componente `App`:

- Configura `moment.locale()` con el idioma detectado (localStorage `language` o `navigator.language`) y personaliza `monthsShort` para ES/EN.
- Inicializa `i18next` inline (sin `initReactI18next`), cargando `translate/es/global.json` y `translate/en/global.json` bajo namespace `global`.
- Inicializa Firebase con `firebaseConfig` en un `useEffect` (idempotente).
- Renderiza el árbol de providers descrito arriba.
- Custom `CloseButton` para toasts basado en un icono FontAwesome.

## Layout raíz público (`components/theme/Barberlytics/pages/Container.jsx`)

Layout minimalista para rutas de autenticación, términos y compra de suscripción. Solo aplica:

- `I18nextProvider` con la misma inicialización inline de `i18next`.
- Manejo de dark-mode (localStorage `theme` o `prefers-color-scheme`).
- `<Outlet/>` de react-router-dom.

Sin `AppContext`, sin loader global, sin toaster — cada pantalla pública maneja su propio estado.

## Shell privado (`components/theme/Barberlytics/Init.jsx`)

Responsabilidades principales:

1. Lee credenciales de `localStorage` (`user`, `token`, `profile`, `profiles`, `company`, `locations`, `locationId`, `timezone`, etc.) en `returnInitInfo()` y las inyecta en `AppContext`.
2. Si no hay `token`/`user` redirige a `/authenticate`.
3. Sincroniza `moment.locale()` con el idioma actual de i18n en cada render.
4. Solicita el menú con `POST /menu` (usando `useFetch`) y procesa la respuesta a un árbol `menu` + mapa de `permissions` que guarda en `AppContext`.
5. Muestra `<Aside>` (menú), `<MainHeader>`, el `<Loader>` global cuando `LoaderContext.loader === true`, `<Outlet/>` con el contenido enrutado y `<Footer>`.
6. Maneja responsive (`mobile` toggle) y dark-mode (`html.className = "dark"` en base a `localStorage.theme` o `prefers-color-scheme`).
7. Refresca el onboarding (`useOnboarding`) al cambiar `app.token`, `app.company`, `app.locationId` o `location.pathname` — sólo para perfiles 2 (Company) y 3 (Business).
8. Muestra `OnboardingWidget` y `OnboardingWelcomeModal` según flags de localStorage (`onboarding_closed_<companyId>`, `onboarding_welcomed_<companyId>`).

## Tema de MUI

No existe `createTheme` ni `ThemeProvider` en el árbol. La app usa el tema **default** de MUI en modo light; el dark-mode se aplica cambiando la clase del `<html>` (`""` vs `"dark"`) y las variables CSS definidas en `assets/css-generated/variables.css` (ver `Design System.md`).

`LocalizationProvider dateAdapter={AdapterMoment}` provee el adapter de fechas para `@mui/x-date-pickers`.

## Toaster global (`ToastContainer`)

Configurado en `App.jsx`:

- `position="top-center"`
- `autoClose={5000}`
- `style={{ width: "100%" }}`
- `closeButton` custom con icono FontAwesome (`fa-xmark`).

Consumido en `handlerApp.jsx` con `showOk`, `showError`, `handlerResponse`.

## Loader global (`components/theme/Loader.jsx`)

Componente simple que envuelve `<CircularProgress/>` de MUI en un `<div className="loader">`. Se muestra desde `Init.jsx` cuando `LoaderContext.loader === true`. Se controla desde cualquier componente vía `HandlerApp().setLoader(bool)`.

## Enlaces

- Ver `[[Routing]]` para el detalle de rutas.
- Ver `[[Global State & Contexts]]` para los providers.
- Ver `[[Design System]]` para variables CSS.
- Ver `[[Firebase]]` para inicialización de Firebase.
