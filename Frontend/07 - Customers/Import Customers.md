---
title: Import Customers
tags: [barberlytics, frontend, customers, feature]
updated: 2026-07-20
type: feature
---
# Import Customers

## Route

`/customers/import`

## Functional

### Description
A 3-step wizard to bulk-import customers from an Excel file. Requires a selected location (`locationId`).

### Flows
1. **Step 1 — Download template**: the user downloads the `.xlsx` template from `${urlBackend}/templates/customer.xlsx`. Optionally sees instructions (pending).
2. **Step 2 — Upload template**: the user uploads the file with `UploadFile` (accepts `.xlsx, .xls`). Shows `UploadFileCard` with name and size; it can be removed. It can move to a "failed upload" state (`stateScreen === 2`) with a button to download errors (pending).
3. **Step 3 — Creating users**: does `POST customers/massive/upload-customers` with `FormData`, then calls `POST charge-customer/user-update` to update the `showUpload` flag in localStorage.

**Alternative flows / edge cases**
- Without `locationId`: shows the error `calendarCreateAppointment.validateLocation` and does not submit.
- The "Exit" button in step 3 returns to `/customers`.
- Cancel in any step triggers a modal via `HeaderEditScreen`.

### Roles with access
- Requires `app.permissions["customers"].includes("import")` — filtered from [[Customers List]] before showing the action.

### Sub-features / actions
- Download the xlsx template.
- Download the instructions guide (TODO).
- Upload/remove the file.
- Download the error report (TODO).

---

## Technical

### Components
- `src/components/pages/Customers/MassiveCharge/CustomersImportInside.jsx` — screen.
- `src/components/pages/Customers/MassiveCharge/CustomersImportInside.css` — styles.
- `utils/UploadFile/UploadFile` — dropzone.
- `atoms/Cards/CardUploadFile/UploadFileCard` — view of the uploaded file.
- `atoms/Buttons/ButtonPrimary`, `ButtonOutline`, `ButtonLink`.
- `Migrar/HeaderScreen/HeaderEditScreen` — header + cancellation.
- `@mui/material` `Stepper`, `Step`, `StepButton`, `StepLabel`, `Divider`.

### State & contexts
- `useState`: `file`, `completed`, `activeStep`, `stateScreen`, `uploadFile`.
- No own context; uses `localStorage` to read `token`, `company`, `locationId`, `profile`.
- `HandlerApp` to display errors.

### Endpoints consumed
| Verb | Route | When | Notes |
|-------|------|--------|-------|
| GET (browser) | `${urlBackend}/templates/customer.xlsx` | Download template button | Downloads via anchor. |
| POST | `${urlBackend}/customers/massive/upload-customers` | "Create clients" button | Multipart `FormData` with `file`. Headers: `Authorization`, `Company`, `Location`, `Profile`. |
| POST | `${urlBackend}/charge-customer/user-update` | After upload | With axios; sets `localStorage.showUpload = false`. |

### External dependencies
- `axios` (for the charge-customer update).
- Native `fetch` (for the multipart upload).
- `@mui/material` Stepper.

### Implementation notes
- The "Download instructive" and "Download errors" steps are marked as TODO in the code.
- The `CustomStepIcon` component is defined inline and colors according to state (completed/active/pending).
- The full path to register with the Router is `customers/import` (uses the same `CustomersImportInside` component).
- Cross-links: [[Customers List]].
