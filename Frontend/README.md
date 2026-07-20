# Barberlytics — Frontend (Web)

Documentación funcional y técnica del panel administrativo **barberlytics-web** (React + CRA).

- Repositorio: `~/Documents/Proyects/barberlytics/barberlytics-web`
- Framework: React 18 · CRA · React Router v6 (`createBrowserRouter`)
- Estado global: `AppContext`, `LoaderContext`, `CalendarContext`
- UI: MUI + Bootstrap grid + design system (`--light-*` / `--dark-*`)
- i18n: `i18next` + `react-i18next` (ES/EN)
- Auth: Firebase (SMS OTP) + token propio (`localStorage`)
- Data: `useFetch` (axios) → `handlerApp` (helper de UX/logging)

## Cómo está organizada esta bóveda

Cada carpeta agrupa un dominio del producto. Dentro, un `_index.md` lista las funcionalidades del dominio, y luego un archivo por pantalla o feature.

Cada archivo de feature sigue este esquema:

```
# Nombre
## Ruta
## Funcional
   - Descripción
   - Flujos (paso a paso)
   - Roles con acceso
   - Sub-funcionalidades / acciones
## Técnico
   - Componentes involucrados (con paths)
   - Estado local y contextos usados
   - Endpoints consumidos (verbos + rutas)
   - Dependencias externas
   - Notas de implementación / edge cases
```

## Mapa de dominios

| # | Carpeta | Contenido |
|---|---------|-----------|
| 01 | Overview | Arquitectura, stack, contextos, i18n, permisos, envs, capa de servicios |
| 02 | Auth | Login, OTP, signup, forgot number, contact, blocked, change number, import onboarding |
| 03 | Subscription & Billing | Planes, compra, aprobado/declinado, transaction bill, download app |
| 04 | Dashboard | 5 tabs (Business, Customers, Barbers, Marketing, AI) + widgets |
| 05 | Calendar & Appointments | Calendario, búsqueda de citas, checkout, booking público |
| 06 | POS & Payroll | Punto de venta, tips, transacciones, payroll |
| 07 | Customers | CRM: lista, ficha, familia, giftcards, notas, reputación, notificaciones, importación |
| 08 | Team | Barberos (comisión/renta), managers, receptionists, users, niveles, working hours, permisos, lineup |
| 09 | Services | Servicios, combos, categorías, resources, lineup, activación por sucursal |
| 10 | Inventory | Products, brands, suppliers, storages, categorías/subcategorías, product-locations |
| 11 | Companies & Locations | Empresas y sucursales |
| 12 | Expenses | Gastos fijos y variables |
| 13 | Marketing | Notifications center, canales, reputación de clientes |
| 14 | Settings | Cargos por servicio, taxes, pricing, online booking, credit card, integración pagos, devices, business closed, business details, permisos, políticas, subscriptions config |
| 15 | Profile & Notifications | Mi perfil, configuración de perfil, notificaciones in-app |
| 16 | Legal & Public | Terms, privacy, 404, download-app |
| 17 | Integrations | Firebase, pasarelas de pago, OTP |
| 99 | Backlog | Findings & tech debt consolidados, endpoints pendientes, TODOs |

## Estado actual (2026-07-18)

Documentación inicial completa. **143 archivos** distribuidos:

| Dominio | Archivos |
|---------|---------:|
| 01 - Overview | 10 |
| 02 - Auth | 9 |
| 03 - Subscription & Billing | 7 |
| 04 - Dashboard | 9 |
| 05 - Calendar & Appointments | 6 |
| 06 - POS & Payroll | 5 |
| 07 - Customers | 11 |
| 08 - Team | 14 |
| 09 - Services | 10 |
| 10 - Inventory | 11 |
| 11 - Companies & Locations | 7 |
| 12 - Expenses | 4 |
| 13 - Marketing | 4 |
| 14 - Settings | 19 |
| 15 - Profile & Notifications | 4 |
| 16 - Legal & Public | 6 |
| 17 - Integrations | 5 |
| 99 - Backlog | 1 |

Ver [[99 - Backlog/Findings & Tech Debt]] para el consolidado de bugs latentes, typos, código muerto y deuda técnica encontrada durante la documentación.

## Convenciones

- Los paths de código son relativos al repo (`src/…`).
- Los endpoints se anotan como `METHOD /api/segment/:param` — el prefijo real vive en `env-*.js`.
- Los roles se refieren a `app.profile` (1–6). Ver `01 - Overview/User Profiles & Permissions.md`.
- Si un endpoint no existe todavía, va marcado con `[BACKEND PENDIENTE]` y se lista además en `99 - Backlog`.
