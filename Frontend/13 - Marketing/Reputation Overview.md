---
title: Reputation Overview
tags: [barberlytics, frontend, marketing, feature]
updated: 2026-07-20
type: feature
---
# Reputation Overview

## Route

`internal` — grouping module; the operational screen lives in [[Customer Reputation]] (`/customer/reputation`).

## Functional

### Description
Reputation is Barberlytics's strategy for capturing, measuring, and responding to customer satisfaction. It translates into three layers:

1. **Post-appointment surveys** — the customer receives an email/push when their appointment ends (configurable in `Settings > Client Satisfaction` — linked at `/client-satisfaction`, no screen in this release).
2. **Manual feedback logging** — the team can create reputation entries per customer (positive/negative, comment, category). See [[Customer Reputation]].
3. **Reputation dashboard** — NPS indicators and review frequency within the general dashboard.

### Strategy
- **Owners and managers** review the review listing to spot barbers with low scores or recurring comments.
- It is used as retention input alongside the `Health Score` and `Client Risk Alerts` KPIs of the AI dashboard.
- Reputation is **not** automatically published to Google/Facebook; it is internal until the team decides what to do with it (respond, contact the customer, offer a discount).

### Flows
1. Customer finishes appointment → notification (email/push) asks them to rate.
2. Customer responds (external channel, if implemented in mobile) or the receptionist captures the response in `/customer/reputation/create`.
3. Owner goes to `/customer/reputation` to review history.
4. The data feeds dashboard metrics.

### Roles with access
- **Owner / Admin / Manager** — yes (create, view, edit).
- **Receptionist** — yes, per permissions (capture responses).
- **Barbers** — can view their own reputation (depending on the role and applied filters).

### Sub-features / actions
- View the review listing.
- Create/edit manual reviews.
- Filter by barber, period, type (positive / negative).

---

## Technical

### Components
- `src/components/pages/CustomerReputation/CustomerReputation.jsx` — listing.
- `src/components/pages/CustomerReputation/CustomerReputationForms.jsx` — form.
- `src/components/pages/CustomerReputation/CustomerReputationView.jsx` — detail.
- Dashboard widgets (`Home.jsx`) — Health Score / Client Risk Alerts.

### State & contexts
- Standard: `AppContext`, `useFetch`, `HandlerApp`.

### Endpoints consumed
| Verb | Path | When | Notes |
|-------|------|--------|-------|
| GET   | `customer/reputation` | On listing | — |
| POST  | `customer/reputation` | On create | — |
| PUT   | `customer/reputation/:id` | On edit | — |
| DELETE| `customer/reputation/:id` | On delete | — |

### External dependencies
- No active external integration. The satisfaction emails are sent by the backend with its own template (no SendGrid/Mailchimp visible from the frontend).

### Implementation notes
- The `/client-satisfaction` link in `SettingsScreen` has no route configured in `Router.jsx` — pending implementation.
- Cross-links: [[Customer Reputation]], [[Channels]], [[Notifications Center]].
