---
title: Subscriptions (config)
tags: [barberlytics, frontend, settings, feature]
updated: 2026-07-20
type: feature
---
# Subscriptions (config)

## Route

- `/configuration/subscriptions` — listing.
- `/configuration/subscriptions/view/:id` — detail.
- `/configuration/subscriptions/create` — create plan.
- `/configuration/subscriptions/edit/:id` — edit plan.

## Functional

### Description
CRUD of the platform's **subscription plan catalog** (super-admin role). Here the plans that owners later see when subscribing are managed. **This is not the screen where the owner buys their plan** — that is [[Buy Subscription]] (`/buy-subscription`) and [[Plans Subscriptions]] (`/plans-subscription`).

### Flows
1. Super-admin goes to `/configuration/subscriptions`.
2. `GET configuration/subscriptions` returns the catalog.
3. Table with columns: `id`, `subscription_name`, `subscription_type`, `subscription_price`, `subscription_duration`, `action`.
4. Per-row actions: view, create, update, delete, activate/inactivate, refresh.

**Alternative flows / edge cases**
- Duration/type filters commented out / not implemented.

### Roles with access
- Only super-admin or a role with `app.permissions["configuration/subscriptions"]`.
- **Owners and barbers must NOT enter here**.

### Sub-features / actions
- Standard CRUD.
- Activate/Inactivate a plan.

---

## Technical

### Components
- `src/components/pages/Subscriptions/Subscriptions.jsx` — listing.
- `src/components/pages/Subscriptions/SubscriptionsView.jsx` — detail.
- `src/components/pages/Subscriptions/SubscriptionsForms.jsx` — create/edit form.
- `react-data-table-component`.

### State & contexts
- `AppContext` — `app.permissions`, `app.menus`.
- Local state: `data`, `permissions`, `menus`, `filters`.

### Endpoints consumed
| Verb | Path | When | Notes |
|-------|------|--------|-------|
| GET   | `configuration/subscriptions` | On mount | — |
| PUT   | `configuration/subscriptions/:id` | On status change | `action: 'updateStatus'`. |
| DELETE| `configuration/subscriptions/:id` | On delete | — |

### External dependencies
- `react-data-table-component`, `react-i18next`.

### Implementation notes
- Not to be confused with the commercial purchase flow in `03 - Subscription & Billing`.
- Cross-links: [[Buy Subscription]], [[Plans Subscriptions]], [[Settings Root]].
