---
title: Plans
tags: [barberlytics, frontend, subscription-billing, feature]
updated: 2026-07-20
type: feature
---
# Plans

## Route

`/plans-subscription`

## Functional

### Description
Public landing page that shows Barberlytics' Professional plan with the Annual/Monthly options, its highlighted features, and CTAs to try it for free or buy. It also serves as a plan-upgrade screen when an existing user comes from an expired subscription.

### Flows
1. The user lands on `/plans-subscription` (via direct URL, from marketing, or from the `SubscriptionExpired` modal triggered in [[OTP Verification]] with error `0276`).
2. On mount, `GET /subscriptions` loads the available plans.
3. `Annual` is selected by default (the `Anual` subscription with `duration: 12`). Switching to `Monthly` selects `Grow` with `duration: 1`.
4. The price is recalculated dynamically and the features are shown in cards.
5. "Try it for free" button (only if `isUpdatePlan === false`) → navigates to `/buy-subscription` with `state: { subscription, planType: "Monthly", free: true }`.
6. "Buy now" button:
   - If `isUpdatePlan === false` → navigates to `/buy-subscription` with `state: { subscription, planType }`.
   - If `isUpdatePlan === true` → `POST /subscriptions/update/plan` with `{ username, subscription_uuid, subscription_total_paid }`; on success, it opens the returned payment link (`response.data.data.link`) in a new window.

**Alternative flows / edge cases**
- Alternative query params (used by the mobile app): `?isUpdatePlan=true&phone=...` — read with `useSearchParams` and used as a fallback when there is no `state`.
- ES/EN language switch.
- If `GET /subscriptions` fails, the screen is left with no visible plans.

### Roles with access
- **Owner** (profile 1) — yes (plan upgrade)
- **Admin** (profile 2) — yes (upgrade)
- **Manager** (profile 3) — n/a
- **Receptionist** (profile 4) — n/a
- **Barber** (profile 5) — n/a
- **Barber (self-employed)** (profile 6) — n/a
- Public without an account — yes (buy/try)

### Sub-features / actions
- Switch Annual/Monthly (`TabsFilter`).
- Start a free trial.
- Buy a plan.
- Upgrade a plan (`isUpdatePlan` flow).
- Language switch.

### Endpoints consumed
| Verb | Route | When | Notes |
|-------|------|--------|-------|
| GET   | `{urlBackend}/subscriptions` | On mount | List of plans with `subscription_name`, `subscription_duration`, `subscription_price`, `subscription_uuid`, `subscription_discount`. |
| POST  | `{urlBackend}/subscriptions/update/plan` | "Buy now" button in `isUpdatePlan` mode | Body: `{ username, subscription_uuid, subscription_total_paid }`. The response contains `data.link`, opened in a new tab. |

---

## Technical

### Components
- `src/components/pages/Subscriptions/PlansSubscriptionsScreen.jsx` — complete screen.
- `src/components/Migrar/componentes/filter/TabsFilter` — Annual/Monthly selector.
- `src/components/atoms/Cards/Calendar/CardDetailsWithIconSimple` — each feature card.
- `ButtonPrimary`, `ButtonOutline`.

### State & contexts
- `useState`: `isUpdatePlan`, `phone`, `loader`, `language`, `data`, `dataFilter`, `planType`, `error`.
- `useLocation`, `useSearchParams` — to read `state` (comes from OTP/other screens) or the query params (comes from the mobile app).
- `useTranslation`.

### External dependencies
- `axios`, `react-i18next`, MUI.

### Implementation notes
- Plan selection **hardcodes** the names (`"Anual"` / `"Grow"`). If they change in the backend, the UI ends up empty.
- `calcTotal()` in update mode uses `dataFilter?.subscription_price * dataFilter?.subscription_duration` and applies `subscription_discount` as a percentage.
- `handleNavigateFree` forces the `Grow`/`Monthly` plan with `free: true`.
- Payment is handled outside the domain via `window.open(link, "_blank")` — see [[Buy Subscription]].
- Cross-links: [[Buy Subscription]], [[Payment Approved]], [[Payment Declined]], [[OTP Verification]].
