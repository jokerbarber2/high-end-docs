---
title: 14 - Settings
tags: [barberlytics, frontend, settings, index]
updated: 2026-07-20
type: index
---
# 14 - Settings

Documentation of all the configuration screens of Barberlytics Web. They all hang off the `SettingsScreen` (menu `/settings`) except a few global routes (`/business-closed`, `/devices`, `/sales-pricing`, etc.) that are reached by deep-link from other contexts.

## Contents

### Root
- [[Settings Root]] — `/settings`. Master menu.

### Account setup
- [[Business Details]] — `/business-details/:id`.
- [[Billing Details]] — `/settings/billing-details`.
- [[Manage Payment Method]] — `/settings/manage-payment`.
- [[Online Booking]] — `/online-booking`.
- [[Business Closed Periods]] — `/business-closed`.
- [[Payment Devices]] — `/devices`.
- [[Delete Account]] — modal inside `/settings`.

### Team
- [[Team Permission]] — `/team-permission`.
- [[Settings Payroll]] — `/settings/payroll`.

### Sales
- [[Sales Taxes]] — `/sales-taxes`.
- [[Taxes Group]] — `/configuration/taxesgroup` + subroutes.
- [[Credit Card]] — `/credit-card`.
- [[Sales Pricing]] — `/sales-pricing`.
- [[Payment Integration]] — `/payment-integration`.
- [[Service Charges]] — `/settings/services-charges` + subroutes.

### Legal / global configuration
- [[Policies]] — `/configuration/policies`.
- [[Subscriptions (config)]] — `/configuration/subscriptions` + subroutes (plan catalog; not to be confused with [[Buy Subscription]]).

### Notifications and customer
- Notifications Center — see [[Notifications Center]] in `13 - Marketing`.

## Cross-cutting notes

- All screens use `HeaderViewScreen`, `HandlerApp`, and `useFetch`.
- Many depend on `app.locationId` — if no location is selected, a notice is shown or saving is disabled.
- Per-role permissions are read from `app.permissions[endpoint]`, which is hydrated at login from the backend (`/login` / `/verifylogin`).
- The `Delete Account` button lives inside the `SettingsScreen` (modal), not as a standalone screen.
