---
title: Companies & Locations
tags: [barberlytics, frontend, companies-locations, index]
updated: 2026-07-20
type: index
---
# Companies & Locations

Index of the administrative module that groups companies and their locations. The company is the legal/corporate entity; each company can have several locations with independent data for address, language, currency, timezone, and gallery.

## Screens

- [[Companies]] — Listing `/companies`.
- [[Company Form]] — Create/edit a company (`/companies/create`, `/companies/edit/:id`).
- [[Company View]] — Company detail (`/companies/view/:id`).
- [[Locations]] — Locations listing `/companies/locations`.
- [[Location Form]] — Create/edit a location (`/companies/locations/create`, `/companies/locations/edit/:id`).
- [[Location View]] — Location detail (`/companies/locations/view/:id`).

## Main endpoints

| Resource | Base endpoint |
|---------|---------------|
| Companies | `companies` |
| Locations | `companies/locations` |
| Location params | `companies/locations/params` |
| Activate/deactivate location | `companies/locations/:id/active`, `companies/locations/:id/inactive` |

## Permissions

Keys in `app.permissions`:
- `companies` — main CRUD.
- `companies/locations` — locations CRUD + `active` to block/enable.

## Notes

- The company is chosen during onboarding and affects all locations.
- Locations feed the global `app.locationId` selector, which governs most operational flows (services, products, calendar, etc.).
- Changing a location's active/inactive status is done from [[Location View]] with the `PUT companies/locations/:id/(active|inactive)` endpoint.
