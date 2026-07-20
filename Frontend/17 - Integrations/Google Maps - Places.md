---
title: Google Maps / Places
tags: [barberlytics, frontend, integrations, feature]
updated: 2026-07-20
type: feature
---
# Google Maps / Places

## Description

**Actual status: NOT implemented.**

Barberlytics Web **does not use** any Google Maps or Google Places library or SDK to autocomplete addresses, show maps, or resolve coordinates. Everything location-related is handled with:

1. **Own backend API** (`general/get-states`, `general/get-cities`) — manual catalogs of countries, states, and cities.
2. **Free-text inputs** — the "Google Maps link" field of [[Business Details]] is a simple `InputTextValidate` where the owner pastes the map URL manually.

## Verification

### `package.json`
No dependencies such as these appear:
- `@googlemaps/js-api-loader`
- `@react-google-maps/api`
- `google-map-react`
- `use-places-autocomplete`

### `index.html`
Does not load the `https://maps.googleapis.com/maps/api/js` script.

### `HandlerCountriesStatesCities` handler
`src/utils/handlerCountriesStatesCities.jsx` exposes two methods:
- `getStates(country)` → `GET general/get-states?country=<code>`.
- `getCities(country, state)` → `GET general/get-cities?country=<code>&state=<code>`.

Both query the own backend; the catalogs come preloaded in the DB.

### Fields with "google maps" or "map"
- `Business Details` → `settingbusiness_google_maps` (array of `{location_google_maps, location_id}`) and `settingbusiness_google_maps_locations` (string per location). Both are just free text.
- `Locations` (`NewLocationsForm`) — uses `HandlerCountriesStatesCities` for dropdowns; there is no embedded map.
- `Customers` (`CustomersForm`) — same for the customer's address.

## Backend endpoints used instead of Places

| Verb | Path | Use |
|-------|------|-----|
| GET   | `general/get-states?country=<code>` | List a country's states/provinces. |
| GET   | `general/get-cities?country=<code>&state=<code>` | List cities. |

The countries probably come from another endpoint (`general/get-countries` or similar) — not verified line by line.

## Consequences / limitations

- There is no address autocomplete. The user manually types street, city, zip.
- There is no geographic validation (e.g., verifying that a zip belongs to that city).
- There is no embedded map to show the location's position.
- The "Google Maps link" UX in Business Details is weak: just an `<input type="text">` with a label.

## Future recommendations

If you want to add maps/places:
1. Install `@react-google-maps/api` or similar.
2. Add the API key in `env-*.js`.
3. Configure domain restrictions in the Google Cloud Console.
4. Replace the address inputs with `PlaceAutocomplete`.
5. Add an embedded `<Map>` in the location detail.

## Cross-links
- [[Business Details]]
- `11 - Companies & Locations` module
- `07 - Customers` module
