---
title: My Profile
tags: [barberlytics, frontend, profile-notifications, feature]
updated: 2026-07-20
type: feature
---
# My Profile

## Route

`/profile`

## Functional

### Description
"My profile" screen for the logged-in user. It groups into cards: account information (name, phone, email, language, timezone), current plan with price and renewal date, saved payment methods, and the last 5 downloadable invoices. It includes an embedded modal with the plans screen to change the subscription.

### Flows
1. The user goes to `/profile`.
2. The following run in parallel:
   - `GET settings/billing-details` — plan, cards, transactions.
   - `GET /data-login/<username_encoded>` — the user's extra email.
3. Four cards are rendered:
   - **Account** — avatar (or icon), name, phone, email, language (`ES`/`EN`), timezone.
   - **Plan** — name, price, next renewal date. The "Change" button opens a modal with `PlansSubscriptionsScreen`.
   - **Payment methods** — list with an icon per brand (`fa-brands fa-cc-visa`, `mastercard`, `amex`, `discover`). The "Manage" button navigates to `/settings/manage-payment`.
   - **Invoices** — the last 5, with date, amount (divided by 100), and a download PDF button. If there are more than 5, a "See all" button navigates to `/settings/billing-details`.
4. Download invoice: `axios GET /settings/billing-details/download/:reference` with manual headers (`Authorization`, `Profile`, `Company`, `Location`). Generates a blob and triggers an `<a download>`.

**Alternative flows / edge cases**
- If there is no plan: shows an empty state with a "Subscribe" CTA.
- If there are no cards: empty message.
- The plans modal uses the full `PlansSubscriptionsScreen` embedded (the same screen as in the commercial flow).
- Transactions are filtered by `bill_delete === 0` and sorted desc by `bill_created_at`.

### Roles with access
- Any authenticated user. Owners and admins will see more info (plan, invoices); barbers will only see their plan if the backend returns it.

### Sub-features / actions
- Download an invoice.
- View all invoices.
- Change plan (opens a modal).
- Go to Manage Payment Method.

---

## Technical

### Components
- `src/components/pages/MyProfile/MyProfile.jsx` — screen.
- `src/components/pages/Subscriptions/PlansSubscriptionsScreen.jsx` — embedded in a modal.
- `src/components/atoms/CentralModal/CentralModal.jsx`.

### State & contexts
- `AppContext` — `app.userFullname`, `app.userPhoto`, `app.language`, `app.timezone`, `app.token`, `app.profile`, `app.company`, `app.locationId`.
- Local state: `billing`, `loading`, `accountExtra`, `plansModalOpen`.

### Endpoints consumed
| Verb | Path | When | Notes |
|-------|------|--------|-------|
| GET   | `settings/billing-details` | On mount and when `locationId` changes | Returns plan, cards, transactions. |
| GET   | `/data-login/<username_encoded>` | On mount | Email and extra data. `username` comes from localStorage and is passed through `handlerApp.encode`. |
| GET   | `/settings/billing-details/download/:reference` | On downloading an invoice | Blob PDF with manual headers. |

### External dependencies
- Direct `axios` (for the blob).
- `moment-timezone` for date formatting.
- `react-i18next`, `react-router-dom`.

### Implementation notes
- `@author Carlos Mendez` in the JSDoc.
- The fetch dependent on `app.locationId` runs, but the screen is global to the user (not per location); this may refresh unnecessarily.
- Cross-links: [[Billing Details]], [[Manage Payment Method]], [[Buy Subscription]], [[Profile Configuration]].
