---
title: "Barberlytics — Frontend (Web)"
tags: [barberlytics, frontend, moc]
updated: 2026-07-20
type: moc
---
# Barberlytics — Frontend (Web)

Functional and technical documentation for the **barberlytics-web** admin panel (React + CRA).

- Repository: `~/Documents/Proyects/barberlytics/barberlytics-web`
- Framework: React 18 · CRA · React Router v6 (`createBrowserRouter`)
- Global state: `AppContext`, `LoaderContext`, `CalendarContext`
- UI: MUI + Bootstrap grid + design system (`--light-*` / `--dark-*`)
- i18n: `i18next` + `react-i18next` (ES/EN)
- Auth: Firebase (SMS OTP) + custom token (`localStorage`)
- Data: `useFetch` (axios) → `handlerApp` (UX/logging helper)

## How this vault is organized

Each folder groups a product domain. Inside, an `_index.md` lists the domain's features, followed by one file per screen or feature.

Each feature file follows this schema:

```
# Name
## Route
## Functional
   - Description
   - Flows (step by step)
   - Roles with access
   - Sub-features / actions
## Technical
   - Components involved (with paths)
   - Local state and contexts used
   - Endpoints consumed (verbs + paths)
   - External dependencies
   - Implementation notes / edge cases
```

## Domain map

| # | Folder | Contents |
|---|---------|-----------|
| 01 | Overview | Architecture, stack, contexts, i18n, permissions, envs, services layer |
| 02 | Auth | Login, OTP, signup, forgot number, contact, blocked, change number, import onboarding |
| 03 | Subscription & Billing | Plans, purchase, approved/declined, transaction bill, download app |
| 04 | Dashboard | 5 tabs (Business, Customers, Barbers, Marketing, AI) + widgets |
| 05 | Calendar & Appointments | Calendar, appointment search, checkout, public booking |
| 06 | POS & Payroll | Point of sale, tips, transactions, payroll |
| 07 | Customers | CRM: list, profile, family, giftcards, notes, reputation, notifications, import |
| 08 | Team | Barbers (commission/rent), managers, receptionists, users, levels, working hours, permissions, lineup |
| 09 | Services | Services, combos, categories, resources, lineup, per-location activation |
| 10 | Inventory | Products, brands, suppliers, storages, categories/subcategories, product-locations |
| 11 | Companies & Locations | Companies and locations |
| 12 | Expenses | Fixed and variable expenses |
| 13 | Marketing | Notifications center, channels, customer reputation |
| 14 | Settings | Service charges, taxes, pricing, online booking, credit card, payment integration, devices, business closed, business details, permissions, policies, subscriptions config |
| 15 | Profile & Notifications | My profile, profile configuration, in-app notifications |
| 16 | Legal & Public | Terms, privacy, 404, download-app |
| 17 | Integrations | Firebase, payment gateways, OTP |
| 99 | Backlog | Consolidated findings & tech debt, pending endpoints, TODOs |

## Current status (2026-07-18)

Initial documentation complete. **143 files** distributed as:

| Domain | Files |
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

See [[99 - Backlog/Findings & Tech Debt]] for the consolidated list of latent bugs, typos, dead code, and technical debt found during documentation.

## Conventions

- Code paths are relative to the repo (`src/…`).
- Endpoints are noted as `METHOD /api/segment/:param` — the real prefix lives in `env-*.js`.
- Roles refer to `app.profile` (1–6). See `01 - Overview/User Profiles & Permissions.md`.
- If an endpoint does not exist yet, it is marked with `[BACKEND PENDING]` and also listed in `99 - Backlog`.
