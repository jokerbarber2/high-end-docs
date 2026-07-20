---
title: Location Form
tags: [barberlytics, frontend, companies-locations, feature]
updated: 2026-07-20
type: feature
---
# Location Form

## Route

`/companies/locations/create` — creation
`/companies/locations/edit/:id` — editing

## Functional

### Description
Robust form to create/edit a location. It collects legal, geographic, and contact data, regional configuration (language, currency, timezone), and a photo gallery.

### Flows
1. On mount it loads `GET companies/locations/params` with lists: companies, countries, currencies, languages, timezones.
2. If there is an `:id`, it loads `GET companies/locations/:id` and fills in.
3. Selecting a country → triggers states; selecting a state → triggers cities (via `HandlerCountriesStatesCities`).
4. The user fills in: name, legal name, tax_id, company, country/state/city, address, zip code, phone, description, language, currency, timezone, image, gallery.
5. Submit: `POST companies/locations` or `PUT companies/locations/:id`. Redirects to the listing.
6. Cancel: confirmation modal via `HeaderEditScreen`.

**Alternative flows / edge cases**
- Uploads a main image (`BoldUploadImage`) and an additional gallery (`UploadGallery`).
- It can update `app.locationId` in the context (uses the imported `setApp`).

### Roles with access
- `create`/`update` in `app.permissions["companies/locations"]`.

### Sub-features / actions
- Country/state/city cascade.
- Timezone selection with local formatting.
- Main image + gallery upload.
- Save / Cancel.

---

## Technical

### Components
- `src/components/Migrar/screens/Locations/NewLocationsForm.jsx` — form.
- `src/components/Migrar/HeaderScreen/HeaderEditScreen.jsx`.
- Inputs: `InputTextValidate`, `InputPhone`, `InputSelect`, `BoldSelectValidated`.
- `src/components/Migrar/BoldUploadImage/BoldUploadImage.jsx`.
- `src/components/Migrar/componentes/files/UploadGallery.jsx`.
- `src/utils/handlerCountriesStatesCities.js` — geographic cascade.

### State & contexts
- `useState`: `companies`, `currencies`, `languages`, `countries`, `states`, `cities`, `country`, `state`, `city`, `timezones`, `formData` (name, legal, tax_id, location, contact, regional config, image, gallery).
- `useContext(AppContext)` — `app`, `setApp`.
- `react-hook-form`.
- Hooks: `useFetch`, `HandlerApp`.

### Endpoints consumed
| Verb | Path | When | Notes |
|-------|------|--------|-------|
| GET | `companies/locations/params` | On mount | Params: companies, countries, currencies, languages, timezones. |
| GET | `companies/locations/:id` | Edit | — |
| POST | `companies/locations` | Create | — |
| PUT | `companies/locations/:id` | Edit | — |

### External dependencies
- MUI (`Divider`), `react-hook-form`, `react-i18next`.

### Implementation notes
- The regional configuration (language, currency, timezone) affects the calendar and the reports.
- Cross-links: [[Locations]], [[Location View]], [[Companies]].
