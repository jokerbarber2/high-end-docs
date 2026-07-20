---
title: Service Charges
tags: [barberlytics, frontend, settings, feature]
updated: 2026-07-20
type: feature
---
# Service Charges

## Route

- `/settings/services-charges` — listing.
- `/settings/services-charges/create` — creation.
- `/settings/services-charges/:id` — editing.

## Functional

### Description
Management of extra charges that can be applied to services and/or products at checkout (example: processing surcharge, service fee, sanitization charge). It allows defining charges by percentage, fixed amount, or both.

### Flows
1. Owner goes to `/settings/services-charges` and sees the list of existing charges in `CardEditAndDelete`.
2. Click "Create" → `/settings/services-charges/create` with an empty form.
3. Fills in `name`, chooses whether it applies to "Full sale" or "Only selected items" (services and/or products), decides whether it is "applicable automatically at checkout", chooses the rate type (`fixed`, `percentage`, `both`) and values.
4. Save → `POST settings/services-charges`.
5. Edit existing → `GET settings/services-charges/:id` → prefills → `PUT settings/services-charges/:id`.
6. Delete from the card → `DELETE settings/services-charges/:id`.

**Alternative flows / edge cases**
- If there are no charges, it shows `EmptyState` with a button directly to create.
- If the percentage is > 100, the input flags an error (validation `max: 100`).

### Roles with access
- **Owner** (profile 1) — yes.
- **Admin** (profile 2) — yes.
- **Manager / Receptionist** — per `app.permissions["settings/services-charges"]` (not loaded into the main menu for these profiles).
- **Barbers** — no.

### Sub-features / actions
- Create a charge.
- Edit a charge (same component as create with `id` in the URL).
- Delete a charge.
- Toggle "Apply automatically at checkout".
- Toggle "Apply only to selected items" with services/products checkboxes.

---

## Technical

### Components
- `src/components/Migrar/screens/Settings/ServicesChargesScreen.jsx` — listing.
- `src/components/Migrar/screens/Settings/ServicesChargesForm.jsx` — form (create + edit).
- `src/components/atoms/Cards/CardEditAndDelete.jsx` — list card.
- `src/components/Migrar/componentes/emptyState/EmptyState.jsx`.

### State & contexts
- `useForm` (react-hook-form) — required, numeric pattern, min/max validations.
- `AppContext` — `app.permissions`, `app.menus`.
- Local state: `selectedSettings` (`charge_full_sale_value` | `charge_only_selected_items`), `selectedRate` (`fixed` | `percentage` | `both`), `selectedCheckboxes` (products/services/checkout).

### Endpoints consumed
| Verb | Path | When | Notes |
|-------|------|--------|-------|
| GET   | `settings/services-charges` | On mount listing | — |
| GET   | `settings/services-charges/:id` | On mount edit | — |
| POST  | `settings/services-charges` | On create | — |
| PUT   | `settings/services-charges/:id` | On edit | — |
| DELETE| `settings/services-charges/:id` | From the card | — |

### External dependencies
- `react-hook-form`, `react-i18next`.

### Implementation notes
- `processFormData` converts booleans to 0/1 before sending to the backend.
- Cross-links: [[Settings Root]], [[Sales Pricing]].
