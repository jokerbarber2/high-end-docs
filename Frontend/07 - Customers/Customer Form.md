---
title: Customer Form
tags: [barberlytics, frontend, customers, feature]
updated: 2026-07-20
type: feature
---
# Customer Form

## Route

`/customers/create` — creation.
`/customers/edit/:id` — editing (same component).

## Functional

### Description
Single form (dual create/edit) to register or modify a customer. It captures personal information, contact, address, and an online-only payment preference.

### Flows
1. On mount, `GET /customers/params` is called to load the country catalog.
2. If there is an `id` (edit), after loading params, `GET customers/:id` is called and the form is filled in.
3. The user uploads an optional image, enters first name, last name, phone, email, country → state → city, address, zipcode, birthday, and the "Payment only online" toggle.
4. On submit:
   - Without id: `POST customers` with the data.
   - With id: `PUT customers/:id` (if the phone contains `*`, it indicates masking and is not sent).
5. On success, it navigates to `/customers`.

**Alternative flows / edge cases**
- Selecting a country reloads states; selecting a state reloads cities via `HandlerCountriesStatesCities`.
- Cancel triggers `HeaderEditScreen` with a confirmation modal (different translation for create/edit).
- Validations: firstName and lastName required (1–40 chars), phone and email required, zipcode 5–8 chars, address max 120.

### Roles with access
- **Owner / Admin / Manager / Receptionist** — yes (administrative users).
- **Barber** — based on `app.permissions["customers"]` including `create`/`update`.

### Sub-features / actions
- Image upload (`BoldUploadImage`).
- Chained selects country → state → city.
- "Payment only online" toggle.

---

## Technical

### Components
- `src/components/Migrar/screens/Customers/CustomersForm.jsx` — screen.
- `src/components/Migrar/HeaderScreen/HeaderEditScreen.jsx` — header with cancellation.
- `src/components/Migrar/BoldUploadImage/BoldUploadImage.jsx` — customer image.
- `Inputs/InputTextValidate`, `InputPhone`, `InputEmail`, `InputSelect`, `InputCalendar`, `InputSwitch`.

### State & contexts
- `react-hook-form` `useForm()` — validation and submit.
- `useState`: `formData`, `country`, `state`, `city`, `countries`, `states`, `cities`.
- `useContext(AppContext)` — `app.timezone`.
- `useFetch`, `HandlerApp`, `HandlerCountriesStatesCities` (getStates, getCities).

### Endpoints consumed
| Verb | Route | When | Notes |
|-------|------|--------|-------|
| GET | `/customers/params` | On mount | Fetches countries. |
| GET | `customers/:id` | On mount if there is an id | Customer data. |
| POST | `customers` | Create submit | Body = formData. |
| PUT | `customers/:id` | Update submit | Removes `customer_phone` if it contains `*` (masked). |

### External dependencies
- `@mui/material` (`Divider`).
- `react-hook-form` for control and validations.
- `react-i18next`.

### Implementation notes
- `customer_origin_create: "INTERNAL"` is sent by default.
- On edit, `filterData` copies only the fields that exist in the initial `formData`.
- Cross-links: [[Customers List]], [[Customer View (Tabs)]].
