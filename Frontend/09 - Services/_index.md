---
title: Services
tags: [barberlytics, frontend, services, index]
updated: 2026-07-20
type: index
---
# Services

Index of the services module. It groups the management of individual services, combos, categories, resources, per-location activation, and ordering (line up) that appears in online booking.

## Screens

- [[Services List]] — Main listing `/services` with Categories, Services, and Combos tabs.
- [[Service Form]] — Create/edit an individual service (`/services/create`, `/services/edit/:id`).
- [[Service View]] — Service detail (`/services/view/:id`).
- [[Service Combos]] — Create/edit/view service combos (`/services/combo/*`).
- [[Services Categories]] — Create/edit categories (`/services/categories`, `/services/categories/create`, `/services/categories/edit/:id`).
- [[Categories Booking Lineup]] — Order of categories within booking (`/services/categories/booking/lineup`).
- [[Services Lineup]] — Order of services and combos within booking (`/services/lineup`, `/services/lineup/combo`).
- [[Resources]] — Resources that can be linked to services (`/services/resources` + view/create/edit).
- [[Activate Service (Location)]] — Activate/deactivate services in the current location (`/services/location/activate-service`).

## Main endpoints

| Resource | Base endpoint |
|---------|---------------|
| Services | `services` |
| Services (combo) | `services-combo`, `app/service` |
| Service categories | `services/categories` |
| Category line up (booking) | `services/categories/booking_line_up` |
| Combo line up per location | `services/lineup/combo/:locationId` |
| Service activation per location | `services/locations/active-service` (GET / PUT `.../:locationId`) |
| Filter by location | `services/services-locations/filter` |
| Resources | `services/resources` |

## Permissions

Keys in `app.permissions`:
- `services` — main CRUD (view/create/update/delete/active/inactive).
- `services/categories` — category CRUD + `update` to reorder (line up).
- `services/services-locations` — `update` to activate/deactivate services per location.
- `services/resources` — resource CRUD.

## Notes

- The entire UI depends on `AppContext` to know whether there is a `locationId` (local admin vs business admin). When no location is selected (`locationId === ""`) the tabs change: the "Locations" tab appears in forms and "Team"/"Advanced" disappear.
- The listing does a plain GET when there is no location, and `services/services-locations/filter` when a location filter is applied.
