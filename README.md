---
title: Barberlytics — Vault
tags: [barberlytics, moc, indice, vault]
updated: 2026-07-18
---

# Barberlytics — Vault de memoria

Raíz del conocimiento de Barberlytics. Cada **proyecto / superficie** vive en su propia carpeta con documentación funcional y técnica.

## Proyectos documentados

| Proyecto | Carpeta | Estado | Superficie |
|---|---|---|---|
| **Frontend (Web Admin)** | `Frontend/` | 143 archivos | Panel administrativo: dashboard, calendar, POS, CRM, team, servicios, inventario, marketing, settings |
| **Booking Flow** | `Booking Flow/` | Documentado | Sistema de reservas: widget embebido, link directo, admin de citas, front desk kiosk |

Pendientes de documentar (crear carpeta cuando arranquen):

- `Backend/` — API Node/Express (endpoints, modelos, jobs, migraciones).
- `Mobile/` — apps iOS / Android (barberos, dueños).
- `Landing/` — sitio público.

---

## Frontend (Web Admin) — mapa

Repo: `~/Documents/Proyects/barberlytics/barberlytics-web`

| # | Carpeta | Archivos | Contenido |
|--:|---------|---------:|-----------|
| 01 | Overview | 10 | Arquitectura, stack, contextos, i18n, permisos, envs, capa de servicios, Firebase, design system, routing |
| 02 | Auth | 9 | Login, OTP, signup, forgot number, contact, blocked, change number, import customer |
| 03 | Subscription & Billing | 7 | Planes, buy, aprobado/declinado, transaction bill, download app |
| 04 | Dashboard | 9 | 5 tabs (Business, Customers, Barbers, Marketing, AI) + widgets |
| 05 | Calendar & Appointments | 6 | Calendario, búsqueda, checkout, customer appointment detail, booking público (WIP) |
| 06 | POS & Payroll | 5 | Punto de venta, tips, transactions, payroll, team commission |
| 07 | Customers | 11 | Lista, ficha, familia, giftcards, notas, reputación, notificaciones, importación |
| 08 | Team | 14 | Barberos (comisión/renta), managers, users, niveles, working hours, permisos, lineup, activate, notifs |
| 09 | Services | 10 | Servicios, combos, categorías, resources, lineup, activación por sucursal |
| 10 | Inventory | 11 | Productos, brands, suppliers, storages, categorías/subcategorías, product-locations |
| 11 | Companies & Locations | 7 | Empresas y sucursales (list/form/view) |
| 12 | Expenses | 4 | Gastos fijos y variables |
| 13 | Marketing | 4 | Notifications center, canales, reputación |
| 14 | Settings | 19 | Service charges, sales taxes, taxes group, pricing, online booking, credit card, payment integration, devices, business closed/details, permisos, políticas, subscriptions config, delete account |
| 15 | Profile & Notifications | 4 | My profile, configuración, notifs in-app |
| 16 | Legal & Public | 6 | Terms, privacy, 404, robots/SEO, footer |
| 17 | Integrations | 5 | Firebase, pasarelas de pago, OTP, Google Maps (no implementado) |
| 99 | Backlog | 1 | **Findings & tech debt** consolidados |

**Entradas clave:** [[Frontend/README|Frontend/README]] · [[Frontend/99 - Backlog/Findings & Tech Debt|Findings & Tech Debt]] · [[Frontend/01 - Overview/Architecture|Architecture]] · [[Frontend/01 - Overview/User Profiles & Permissions|Profiles]] · [[Frontend/01 - Overview/Routing|Routing]]

---

## Booking Flow — mapa

Repo: `~/Documents/Proyects/barberlytics/widget` (monorepo con 2 builds que comparten motor)

- Sitio TanStack Start (SSR) — kiosco, link directo, my-appointments, sitio demo.
- Widget embebible (IIFE) — `.js` que los negocios insertan en su web.

**Bloques:**

| Bloque | Funcional | Técnico |
|--------|-----------|---------|
| Widget embebido | [[Widget — Funcional]] | [[Widget — Técnico]] |
| Booking directo (link) | [[Directo — Funcional]] | [[Directo — Técnico]] |
| Admin de citas | [[Admin — Funcional]] | [[Admin — Técnico]] |
| Front Desk (kiosco) | [[Front Desk — Funcional]] | [[Front Desk — Técnico]] |

**Base transversal:** [[00 - Arquitectura General]] · [[Núcleo Compartido]] · [[Referencia - Capa de Servicios API]] · [[Booking Flow (Índice)]]

---

## Convenciones de documentación

Cada archivo de feature sigue este esquema (ver `Frontend/00 - Index/_TEMPLATE.md`):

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

- Paths de código son relativos al repo (`src/…`).
- Endpoints se anotan como `METHOD /api/segment/:param` — el prefijo real vive en `env-*.js`.
- Roles usan `app.profile` 1–7 (ver [[Frontend/01 - Overview/User Profiles & Permissions|tabla oficial]]).
- Enlaces cruzados con `[[nombre]]` para navegar entre fichas.
- Sin emojis en el contenido; sí en índices de alto nivel.

## Perfiles de usuario (Frontend)

| profile | Rol |
|--------:|-----|
| 1 | Superuser |
| 2 | Company |
| 3 | Business / Owner |
| 4 | Manager (local admin) |
| 5 | Barber Commission |
| 6 | Barber Rent |
| 7 | Front Desk (receptionist) |

Fuente: `DropdownProfile.jsx#returnProfileLabel`. Ver [[Frontend/01 - Overview/User Profiles & Permissions]].

## Mantenimiento del vault

- Al **agregar una feature al código**, crea/actualiza el `.md` correspondiente en el dominio pertinente.
- Al **encontrar un bug o deuda técnica**, añádelo a [[Frontend/99 - Backlog/Findings & Tech Debt]].
- Al **cambiar arquitectura, endpoints o perfiles**, actualiza primero el doc de Overview que corresponda; el resto son detalles derivados.
- Si un dominio nuevo aparece (Backend / Mobile), crea su carpeta hermana y su README con el mismo formato.
