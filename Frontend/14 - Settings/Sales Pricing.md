---
title: Sales Pricing
tags: [barberlytics, frontend, settings, feature]
updated: 2026-07-20
type: feature
---
# Sales Pricing

## Route

`/sales-pricing`

## Functional

### Description
Configuration of the location's operating currency and the pricing criterion with or without tax included. Products and services use these values to calculate totals at checkout.

### Flows
1. The user goes to `/sales-pricing`.
2. `GET settings/pricing/params` returns the currencies catalog.
3. `GET settings/pricing` returns the current configuration.
4. Selects a currency and chooses between "Price without tax" (0) or "Price with tax included" (1).
5. Save → `PUT settings/pricing`.

**Alternative flows / edge cases**
- If there is no prior data, `price_tax_included = 0` by default.
- The toggle is a custom visual (two radios with `.checkbox-pricing-active`).

### Roles with access
- **Owner / Admin / Manager / Receptionist** — per permissions (visible in `SettingsScreen`).
- **Barbers** — no.

### Sub-features / actions
- Change currency.
- Toggle "Include tax in price".

---

## Technical

### Components
- `src/components/Migrar/screens/Settings/SettingsPricingScreen.jsx`.
- `InputSelect`, `HeaderViewScreen`.

### State & contexts
- `AppContext` — `app.locationId`.
- `useForm` (react-hook-form).
- Local state: `selected`, `currencies`, `form`.

### Endpoints consumed
| Verb | Path | When | Notes |
|-------|------|--------|-------|
| GET   | `settings/pricing/params` | On mount and when `locationId` changes | Returns `currencies`. |
| GET   | `settings/pricing` | After params | Current config. |
| PUT   | `settings/pricing` | On save | Sends `currency` and `price_tax_included`. |

### External dependencies
- `react-i18next`.

### Implementation notes
- The `selected` state (0 | 1) is the real value; the visual radios depend on this integer.
- Cross-links: [[Settings Root]], [[Sales Taxes]], [[Service Charges]].
