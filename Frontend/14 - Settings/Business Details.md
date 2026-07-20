---
title: Business Details
tags: [barberlytics, frontend, settings, feature]
updated: 2026-07-20
type: feature
---
# Business Details

## Route

`/business-details/:id`

## Functional

### Description
Configuration of the business (company) and its locations: logo, name, timezone, time format, week start day, working hours, non-working holidays, social media links (Website, Instagram, Facebook), and Google Maps per location.

### Flows
1. The user arrives from `SettingsScreen > Business details` with `/business-details/:companyId`.
2. `GET settings/business-details/params` returns `timezones`, `time_format`, `days`, `holidays`, `locations`, `languages`.
3. `GET settings/business-details/:id` returns the current data.
4. The UI branches:
   - **Owner (profile 3) with no location or with a single one** — sees `businessInfo` (logo + name) + `timeAndCalendar` + `onlineLinks` with `ButtonAddLocation` (multiple URLs per location).
   - **Profile 4 or (profile 3 with locationId)** — sees `timeAndCalendar` + `onlineLinks` with a single `settingbusiness_google_maps_locations` input for the active location.
5. Edit fields and save (`POST settings/business-details`):
   - Converts `settingbusiness_holidays` into `[{name, name_spanish}]`.
   - Converts `start_hour`/`end_hour` into `YYYY-MM-DD HH:mm` with `moment`.
   - If there is a selected location, it sends `settingbusiness_google_maps: [{location_google_maps, location_id}]`.
6. On save, it updates `AppContext` with `startHour`, `endHour`, `formatHour` and persists them in `localStorage`.

**Alternative flows / edge cases**
- The profile comparison uses `app.profile === 3` (owner) with multiple branches depending on the number of locations.
- Holidays come as a JSON string and are parsed in `filterData`.
- Does not use the Google Places API — the Google Maps input is just a textbox that stores the URL.

### Roles with access
- **Owner** (profile 1/2/3 depending on context) — yes.
- **Manager** (profile 3 with location) — reduced view.
- **Receptionist** (profile 4) — reduced view.
- **Barbers** — no.

### Sub-features / actions
- Upload/change logo (`BoldUploadImage`).
- Edit timezone, time format, week start.
- Configure operating hours.
- Mark holidays (multi-select).
- Edit website, Instagram, Facebook URLs.
- Edit Google Maps link per location.

---

## Technical

### Components
- `src/components/Migrar/screens/Settings/BusinessDetailsScreen.jsx`.
- `src/components/Migrar/BoldUploadImage/BoldUploadImage.jsx`.
- `InputTime`, `InputSelect`, `InputSelectCheck`, `InputTextValidate`.
- `ButtonAddLocation`, `CardBlueMessages`.
- `HeaderViewScreen`.

### State & contexts
- `AppContext` — `app.profile`, `app.locationId`, `app.locations`, `setApp` to persist time/format.
- `useForm` with `trigger` and custom validations.
- Local state: `timeZone`, `timeFormat`, `startWeek`, `holidays`, `locations`, `languages`, `form`.
- `moment-timezone` for formatting.

### Endpoints consumed
| Verb | Path | When | Notes |
|-------|------|--------|-------|
| GET   | `settings/business-details/params` | On mount | Returns catalogs. |
| GET   | `settings/business-details/:id` | After params | Current config. |
| POST  | `settings/business-details` | On save | — |

### External dependencies
- `moment-timezone`.
- MUI `Divider`, `react-hook-form`, `react-i18next`.
- Does **NOT** use the Google Maps SDK.

### Implementation notes
- The Google Maps input stores a free string; the user should paste the business's Google Maps link.
- Cross-links: [[Settings Root]], [[Online Booking]], [[Google Maps - Places]].
