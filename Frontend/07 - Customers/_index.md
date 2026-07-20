---
title: Customers
tags: [barberlytics, frontend, customers, index]
updated: 2026-07-20
type: index
---
# Customers

Index of the Barberlytics customers module. This module covers the full customer lifecycle in the barbershop: creation, editing, viewing, notes, reputation, notifications, bulk import, family members (known), and giftcards.

## Screens

- [[Customers List]] — Main `/customers` listing with filters by customer type (New, Retention, Repeat, VIP, Pre-churn, Churn, Recovered, Block) and import/export actions.
- [[Customer Form]] — Creation form (`/customers/create`) and edit form (`/customers/edit/:id`).
- [[Customer View (Tabs)]] — Customer detail (`/customers/:id`) with tabs: Overview, Profile, Appointments, Payment, Products.
- [[Customer Family (Known)]] — Registration of family members/acquaintances associated with the customer (`/customers/:idParent/create/known`).
- [[Import Customers]] — Bulk import via Excel (`/customers/import`) with a 3-step stepper.
- [[Customer Giftcards]] — Giftcards bought and received by the customer (`/customers/view/:id/giftcards`).
- [[Giftcard View]] — Detail of a single giftcard (`/giftcards/view/:id`).
- [[Customer Notifications]] — Customer notification preferences by SMS/email (`/notificaciones/customer/...`).
- [[Customer Notes]] — CRUD of notes associated with customers (`/customer/notes` + view/create/edit).
- [[Customer Reputation]] — CRUD of reputation / ratings (`/customer/reputation` + view/create/edit).

## Main endpoints

| Resource | Base endpoint |
|---------|---------------|
| Customers | `customers` |
| Family members | `customers/knowns` |
| Notes | `customer/notes` |
| Reputation | `customer/reputation` |
| Notifications | `customer/show/notification/:id`, `customers/add/notification` |
| Customer giftcards | `customers/:id/giftcards` |
| Giftcards | `giftcards/:id` |
| Bulk import | `customers/massive/upload-customers` |
| Export | `download-customers?filter={type}` |

## Permissions

The keys used in `app.permissions` for this module are:
- `customers` — main CRUD (view/create/update/delete/import/download/active/inactive).
- `customers/knowns` — family members.
- `customers/notes` — customer notes.
- `customer/notes` — standard notes CRUD (internal module).
- `customer/reputation` — reputation CRUD.
- `calendar` — to create appointments from the customer view.
