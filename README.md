---
title: Barberlytics — Vault
tags: [barberlytics, moc, index, vault]
updated: 2026-07-20
type: moc
---

# Barberlytics — Memory Vault

Root of the Barberlytics knowledge base. Every **project / product surface** lives in
its own top-level folder with functional and technical documentation. The structure
every area follows is defined in [[VAULT-GUIDELINES]] — read it before creating or
restructuring an area.

Everything in this vault is written in **English**.

## Documented areas

| Area | Folder | Status | Surface |
|---|---|---|---|
| **Frontend (Web Admin)** | `Frontend/` | 143 files | Admin panel: dashboard, calendar, POS, CRM, team, services, inventory, marketing, settings |
| **Booking Flow** | `Booking Flow/` | Documented | Booking system: embedded widget, direct link, appointment admin, front-desk kiosk |
| **Website (High End Barbershop)** | `Website/` | Documented | Public marketing site (Next.js App Router): pages, components, animations, SEO, and Growthzilla widgets (booking, gift cards, pay) |

Not documented yet (create the sibling folder when they start):

- `Backend/` — Node/Express API (endpoints, models, jobs, migrations).
- `Mobile/` — iOS / Android apps (barbers, owners).

---

## Frontend (Web Admin) — map

Repo: `~/Documents/Proyects/barberlytics/barberlytics-web`

| # | Folder | Files | Contents |
|--:|--------|------:|----------|
| 01 | Overview | 10 | Architecture, stack, contexts, i18n, permissions, envs, services layer, Firebase, design system, routing |
| 02 | Auth | 9 | Login, OTP, signup, forgot number, contact, blocked, change number, import customer |
| 03 | Subscription & Billing | 7 | Plans, buy, approved/declined, transaction bill, download app |
| 04 | Dashboard | 9 | 5 tabs (Business, Customers, Barbers, Marketing, AI) + widgets |
| 05 | Calendar & Appointments | 6 | Calendar, search, checkout, customer appointment detail, public booking (WIP) |
| 06 | POS & Payroll | 5 | Point of sale, tips, transactions, payroll, team commission |
| 07 | Customers | 11 | List, profile, family, giftcards, notes, reputation, notifications, import |
| 08 | Team | 14 | Barbers (commission/rent), managers, users, levels, working hours, permissions, lineup, activate, notifs |
| 09 | Services | 10 | Services, combos, categories, resources, lineup, per-location activation |
| 10 | Inventory | 11 | Products, brands, suppliers, storages, categories/subcategories, product-locations |
| 11 | Companies & Locations | 7 | Companies and locations (list/form/view) |
| 12 | Expenses | 4 | Fixed and variable expenses |
| 13 | Marketing | 4 | Notifications center, channels, reputation |
| 14 | Settings | 19 | Service charges, sales taxes, taxes group, pricing, online booking, credit card, payment integration, devices, business closed/details, permissions, policies, subscriptions config, delete account |
| 15 | Profile & Notifications | 4 | My profile, configuration, in-app notifs |
| 16 | Legal & Public | 6 | Terms, privacy, 404, robots/SEO, footer |
| 17 | Integrations | 5 | Firebase, payment gateways, OTP, Google Maps (not implemented) |
| 99 | Backlog | 1 | Consolidated **findings & tech debt** |

**Key entries:** [[Frontend/README|Frontend home]] · [[Frontend/99 - Backlog/Findings & Tech Debt|Findings & Tech Debt]] · [[Architecture]] · [[User Profiles & Permissions|Profiles]] · [[Routing]]

---

## Booking Flow — map

Repo: `~/Documents/Proyects/barberlytics/widget` (monorepo with 2 builds that share one engine)

- TanStack Start (SSR) site — kiosk, direct link, my-appointments, demo site.
- Embeddable widget (IIFE) — a `.js` businesses drop into their site.

| # | Folder | Contents |
|--:|--------|----------|
| 01 | Overview | Architecture, Shared Core (the `BookingFlow` engine), API Services Layer |
| 02 | Blocks | Embedded Widget, Direct Link, Appointment Admin, Front Desk |

**Key entries:** [[Booking Flow/README|Booking Flow home]] · [[Architecture]] · [[Shared Core]] · [[API Services Layer]]

---

## Website (High End Barbershop) — map

Repo: `~/Documents/Proyects/barberlytics/website/Highend-Barbershop-` (app in `site/`)

Public marketing site on Next.js 16 (App Router) + React 19. No backend of its own:
all commerce (booking, gift cards, payments) is delegated to external Growthzilla
widgets.

| # | Folder | Contents |
|--:|--------|----------|
| 01 | Overview | Architecture, tech stack, design system & animations, SEO & metadata |
| 02 | Pages | Home, About, Services, Blog, Careers, Gift Cards, Private Events, Thank You |
| 03 | Components | Header, Footer, Growthzilla Scripts, animation/decorative components |
| 04 | Integrations | Growthzilla Booking, Gift Card Widget, Buy Now / Pay Widget |
| 99 | Backlog | Findings & tech debt (dead code, SEO gaps, hardcoded IDs) |

**Key entries:** [[Website/README|Website home]] · [[Growthzilla Scripts]] · [[Website/99 - Backlog/Findings & Tech Debt|Findings & Tech Debt]]

---

## Documentation conventions

Full rules live in [[VAULT-GUIDELINES]]. In short, every feature doc follows this schema
(see each area's `00 - Index/_TEMPLATE.md`):

```
# Name
## Route
## Functional
   - Description
   - Flows (step by step)
   - Roles with access
   - Sub-features / actions
## Technical
   - Components (with paths)
   - State & contexts
   - Endpoints consumed (verbs + routes)
   - External dependencies
   - Implementation notes / edge cases
```

- Code paths are relative to each area's repo (`src/…`).
- Endpoints are annotated as `METHOD /api/segment/:param` — the real host/prefix lives in
  the area's env config.
- Roles use `app.profile` 1–7 (see the official table below).
- Cross-link with `[[wikilinks]]` to navigate between docs.
- No emojis in body content; emojis are allowed only in high-level index tables.

## User profiles (Frontend)

| profile | Role |
|--------:|------|
| 1 | Superuser |
| 2 | Company |
| 3 | Business / Owner |
| 4 | Manager (local admin) |
| 5 | Barber Commission |
| 6 | Barber Rent |
| 7 | Front Desk (receptionist) |

Source: `DropdownProfile.jsx#returnProfileLabel`. See [[User Profiles & Permissions]].

## Vault maintenance

- When you **ship a feature in code**, create/update the matching `.md` in the right domain.
- When you **find a bug or tech debt**, add it to that area's `99 - Backlog/Findings & Tech Debt`.
- When you **change architecture, endpoints, or profiles**, update the relevant Overview doc
  first; the rest are derived details.
- When a **new area appears** (Backend / Mobile), create its sibling folder and README with
  the same format — see [[VAULT-GUIDELINES]] §6.
