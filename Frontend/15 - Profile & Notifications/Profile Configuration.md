---
title: Profile Configuration
tags: [barberlytics, frontend, profile-notifications, feature]
updated: 2026-07-20
type: feature
---
# Profile Configuration

## Route

`/configuration/profile/:id`

## Functional

### Description
Legacy form for editing the user's personal data (first name, middle name, last names, sex, email, phone, extension, birth date, occupation, marital status). It is reached by deep-link with the user's `id`.

### Flows
1. The user arrives at `/configuration/profile/:id`.
2. `GET configuration/profile?action=getParamsUpdate` returns catalogs for `sex` and `maritalstatus`.
3. If `id` is present: `GET configuration/profile/:id` prefills the form.
4. The user edits and saves:
   - Without `id`: `POST configuration/profile` (create).
   - With `id`: `PUT configuration/profile/:id` (update).
5. On success → navigates to `/configuration/profile` (does not exist) or `/` depending on the flow.

**Alternative flows / edge cases**
- Legacy design with MUI `TextField` variant standard.
- `person_birthdate` is handled as `moment` and formatted to `YYYY-MM-DD`.
- The post-create return route is incorrect (`/configuration/profile` does not exist in Router).

### Roles with access
- Any user with `app.permissions["configuration/profile"]` — in practice everyone can edit their own profile.

### Sub-features / actions
- Edit / create profile.
- Birth date selector with MUI's `DatePicker`.

---

## Technical

### Components
- `src/components/pages/UsersProfile/UserProfileForm.jsx`.
- MUI `TextField`, `@mui/x-date-pickers` `DatePicker`.
- `BoldSelect` (local utility for selects).

### State & contexts
- `AppContext` — `app.permissions`.
- Local state: `data`, `formData`, `maritalStatusList`, `sexList`, `birthdate`.

### Endpoints consumed
| Verb | Path | When | Notes |
|-------|------|--------|-------|
| GET   | `configuration/profile?action=getParamsUpdate` | On mount | Sex + maritalStatus. |
| GET   | `configuration/profile/:id` | If there is an `id` | — |
| POST  | `configuration/profile` | On create | — |
| PUT   | `configuration/profile/:id` | On update | — |

### External dependencies
- `moment-timezone`, MUI, `react-i18next`.

### Implementation notes
- A screen that is a candidate to deprecate in favor of [[My Profile]] + a modern editable version.
- Cross-links: [[My Profile]].
