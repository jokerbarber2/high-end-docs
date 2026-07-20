---
title: Credit Card
tags: [barberlytics, frontend, settings, feature]
updated: 2026-07-20
type: feature
---
# Credit Card

## Route

`/credit-card`

## Functional

### Description
Configuration of the fee or surcharge applied when the customer pays with a credit card. It can be enabled/disabled, and you can define a visible name ("CC Fee", "Visa surcharge", etc.), a value, and its type (`%` or a fixed amount `$`).

### Flows
1. The user goes to `/credit-card`.
2. `GET settings/feecreditcard` returns the config (it may come empty → reset).
3. The "Enable" toggle (`settingfeecreditcard_enable`) enables/disables the inputs.
4. Enters a name + rate + selects the type (`0` = percentage, `1` = fixed).
5. Save → `POST settings/feecreditcard`.

**Alternative flows / edge cases**
- If the rate is a percentage (`cardType === 0`) it validates `max: 100`.
- If it is fixed (`cardType === 1`) it manually validates up to 12 integers and 2 decimals.
- When `enable = 0` the inputs are disabled.

### Roles with access
- **Owner / Admin / Manager** — per `SettingsScreen`.
- **Barbers** — no.

### Sub-features / actions
- Toggle enable/disable.
- Edit name, rate, and type.

---

## Technical

### Components
- `src/components/Migrar/screens/Settings/SettingsCreditCardScreen.jsx`.
- `InputSwitch`, `ButtonToggle`, `InputTextValidate`, `HeaderViewScreen`.

### State & contexts
- `AppContext` — `app.locationId`, `app.profile`.
- `useForm` with `watch` for `settingfeecreditcard_enable` and `settingfeecreditcard_type`.
- Local state: `settingfeecreditcardType`, `form`.

### Endpoints consumed
| Verb | Path | When | Notes |
|-------|------|--------|-------|
| GET   | `settings/feecreditcard` | On mount and when `locationId`/`profile` changes | Returns `data[0]` or empty. |
| POST  | `settings/feecreditcard` | On save | Parses rate to float. |

### External dependencies
- MUI `Divider`, `react-hook-form`, `react-i18next`.

### Implementation notes
- The `ButtonToggle` uses `valueButtonLeft={0}` and `valueButtonRight={1}` with `fa-percent`/`fa-dollar-sign` icons.
- Cross-links: [[Settings Root]], [[Sales Pricing]], [[Payment Integration]].
