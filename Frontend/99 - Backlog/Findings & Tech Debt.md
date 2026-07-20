---
title: Findings & Tech Debt
tags: [barberlytics, frontend, backlog, feature]
updated: 2026-07-20
type: feature
---
# Findings & Tech Debt

Consolidated list of everything detected during the initial documentation (2026-07-18). Items are grouped by severity. When an item already has its own note in another doc, it is linked with `[[…]]`.

---

## 1. Latent runtime bugs (fix ASAP)

### Auth / Onboarding
- **[[Signup]] / [[Contact]] / [[Forgot Number]]** — in the `success === false` branch of the `.then` they reference `error.response.data.message`, but `error` does not exist in that scope. A `ReferenceError` waiting to happen.
- **[[Login]] / [[Change Number]]** — they access `error.response.data.message` in `.catch` without checking that `error.response` exists. A network error crashes the screen.
- **[[OTP Verification]]** — `locations[0].location_id` without a guard when `locations` comes empty; same problem with `error.response.data.message`. Two floating help buttons rendered (duplicate).
- **[[Import Customer Onboarding]]** — `doItLater` does not set `setLoader(true)` before the POST; the spinner never appears.

### Dashboard / Reports
- **[[Marketing Tab]]** — `conversionByChannel` is read **inconsistently**: `Home.jsx:690` treats it as a root array (for `kpiBestChannel`), but `Home.jsx:607` and `Home.jsx:1290` read it as `.channels`. One of the two breaks. **Blocking for the Marketing tab.**
- **[[Business Tab]] / [[Customers Tab]]** — mapping by hardcoded index (`data.appointments[0..3]`, `distributionPayment[0..4]`, `appointmentRequestTime[0..2]`). Any order change in the backend breaks the mapping.

### Customers / Team
- **[[Customer Notifications]]** — the Hours and Minutes inputs of "barber reminder" share the same key `usernotification_barber_reminder`; they overwrite each other.
- **[[Checkout Appointment]]** — `id` arrives via `location.state`; if the user refreshes, it is lost and the component breaks.

### Legal
- **[[Privacy Policies]]** — filters by `policy_type !== "Terms and Conditions"` when it should be `=== "Privacy Policies"`. Shows garbage if more types appear.

---

## 2. Broken routes / invalid navigation

- **`team/workinghours`** — declared in `Router.jsx` with `element: ""` (renders nothing). See [[Working Hours]].
- **[[Transactions]]** — the "create" button navigates to `/transactions/create`, a route that **does not exist** in the Router.
- **[[Subcategories]]** — `SubcategoriesForm.jsx` redirects to `/inventory/subcategories` (list) after submit; that route does not exist either.
- **[[Settings Root]]** — `SettingsScreen.jsx` has `NavLink to="//settingssettings/billing-details"` (double slash and double prefix). Duplicate "Commission" item in the Owner view. Link to `/client-satisfaction` with no declared route.
- **[[Transaction Bill]]** — the help button does `nav('contact')` with a relative route that does not exist under `/transaction-bill/:id`.
- **[[Payment Approved]]** — the route itself has the typo `payment-aproved`.
- **[[Customer Appointment Detail]]** — param with the typo `appoinmentId` (missing `t`).

---

## 3. Current typos

| Location | Typo | Note |
|-----------|------|------|
| `src/hooks/useFecth.js` | `useFecth` | Missing `h`. Imported this way across the repo. |
| `src/router/Router.jsx` | `payment-aproved` | Route. |
| Router + AppointmentDetailScreen | `appoinmentId` | Param. |
| `Settings/ManagePaymentMothodScreen.jsx` | `Mothod` | Filename. |
| `DownloadAppScreen.jsx` | `barbelytics.com` | Bottom link (missing `r`). |
| Backend endpoint | `team/barbers/delele-users` | Team DELETE. |
| Backend endpoint | `unsuscribe-users/:userId` | Delete account. |
| Backend response | `percentage_appointmnet` | Missing `e`. |
| `MainHeader.jsx` | `fireabseUtil` | Variable. |

All the backend ones require coordination (do not fix unilaterally).

---

## 4. Dead / legacy code

- `ServicesComboFormsTabs_eliminar.jsx` — legacy file with the "eliminar" suffix.
- `Home.jsx:433-509` — commented-out block (~75 lines) of previous versions replaced by `useMemo`.
- `Transactions.jsx` — empty `delete` case in the actions switch.
- `pages/Barbers (users)/` + `pages/TeamMembers/` — coexist with the migrated version in `Migrar/screens/Team/`. Candidates to deprecate.
- `TaxesGroup.jsx` vs `TaxesScreen.jsx` — duplicated functionality (legacy vs new). See [[Sales Taxes]] and [[Taxes Group]].
- `AppointmentSummaryCard` — two versions exist: `atoms/Cards/Categories/` (used) and `BookingFlow/components/` (no consumers).
- `organisms/Footer.jsx` — exists but is **not used consistently**. Each public page (Login, VerifyOTP, ForgotNumber, SignUp, Contact, Terms, Privacy, Error404) duplicates the markup inline. See [[Footer]].
- `/booking` (public) — only a `TestScreen` with a placeholder modal. The whole `BookingFlow/screens/` has 1 test file. Unimplemented module.
- **[[Search Appointment]]** — `BodyViewBlockTimeModal` / `BodyCreateBlockTimeModal` modals rendered without a handler to open them.
- **[[Widgets Preview]]** — hidden, unlinked route.
- `Brands.jsx` / `Suppliers.jsx` use `parent="Services"` (inherited copy-paste). See [[Brands]] / [[Suppliers]].

---

## 5. Debug leftovers in production

- `console.log("AQUI ENTRO", calendar)` en `Month.jsx:44`.
- `console.log(error)` en `Transactions.jsx:41`.
- `console.log(data, "dataaa")` en `TaxesScreen.jsx`.

---

## 6. Technical debt — refactor candidates

| File                   | Lines   | Problem                                                                                            |
| ------------------------- | -------- | --------------------------------------------------------------------------------------------------- |
| `Home.jsx`                | 1576     | 5 tabs + embedded subcomponents (SmartSuggestions) + fetch + transformations in a single file. |
| `TeamFormTabs.jsx`        | 1500+    | Giant switch/case duplicating screens per profile × locationId × dualProfile combination.          |
| `CheckoutAppointment.jsx` | 1220     | ~30 useState.                                                                                       |
| `CalendarTeam.jsx`        | 1214     | Shares >70% with `CalendarBarber.jsx` (1075).                                                      |
| `OnlineBookingScreen.jsx` | ~1200    | Massive duplication between the `profile ≤ 3` and `profile ≥ 4` branches.                          |
| `Payroll*Screen.jsx` (×3) | ~500 each | Nearly identical. Extract `usePayroll(type)`.                                                       |

Others:
- `isBarberProfile` duplicated inline in `DashboardTabs.jsx`, `Home.jsx`, `FilterDashboard.jsx` as `app.profile === 5 || app.profile === 6`. Candidate for a shared helper.
- Payroll download uses native `fetch` with manual `localStorage` headers instead of the `useFecth` interceptor (3 places with duplicated auth).
- `NotificacionesCustomer` / `NotificacionesBarbers` use `window.location.href` to "refresh" after submit (loses SPA state).

---

## 7. Configuration / environments / security

- **`env-dev.js` points to production** (`https://backend.barberlytics.com`, `bookings_prod` collection). Misleading historical naming — see [[Environments]].
- **`env-local.js` is versioned** in git. Recent commits modify it (`d7530b09 update dns for ssl connection`). It should be in `.gitignore`.
- **`firebaseConfig` duplicated** across 3 files with a minor inconsistency in `storageBucket` (`.firebasestorage.app` vs `.appspot.com`). All environments use the same Firebase project `barberlytics-dev`; the dev/staging/prod separation is done only by Firestore collection prefix.
- **FCM `vapidKey` hardcoded** in `FirebaseUtil.jsx`.
- **There are no declarative protected routes**. Security rests on (a) the backend not including menu entries if there is no permission, and (b) the `useFecth` interceptor that reacts to `code === "0001"` and `action === "closeSession"`.
- **Firebase Auth is not used for login**: only `signInAnonymously` to be able to read Firestore. OTP runs through the own backend (`/login` + `/verifylogin`). See [[SMS & OTP]].

---

## 8. Hardcoded / incomplete i18n

- `handlerApp.formatCurrency` is **always in USD**, ignores `app.currency`.
- `handlerApp.showAlertLocation` — message hardcoded in Spanish (no `t()`).
- **[[Plans]]** hardcodes plan names (`"Anual"`, `"Grow"`). If the backend renames them, the UI ends up empty.
- **[[Buy Subscription]]** — `priceAdditionalStore = 100` hardcoded. Variables `totalBill`, `messageError`, `signup` declared but unused. Additional stores section commented as `TODO: Release 2`.
- **[[Customer Notes]]** / **[[Customer Reputation]]** — hardcoded text "En esta sección podrás tener todo el control de tus productos." (a literal Spanish UI string copied from another module).
- **[[Barber View]]** — areas of interest hardcoded (Haircut, Beard, Color).
- **[[Giftcard View]]** — fields "PENDIENTE API" and "Pendiente en la BD" hardcoded (literal Spanish UI strings).
- **[[Categories Booking Lineup]]** — `TODO: AQUI VA UN NAVBAR`.
- **[[Download App]]** — store URLs are placeholders (`idXXXXXXXXX`, `com.tuapp`).
- **[[Payment Declined]]** — the POST body has 11 fields but `handleResetParams` clears 13 (asymmetric with Approved).

---

## 9. Backend pending

Living documentation of what the frontend needs but does not have an endpoint for yet:

- **Google Maps / Places** — **not implemented**. There are no dependencies in `package.json`, and the script is not loaded in `index.html`. Only URLs and addresses are stored as free text; countries/states/cities come from the backend (`general/get-states`, `general/get-cities`).
- **Retention per barber** (dashboard).
- **List of "new customers who did not return"** (owner action loop).
- **Real capacity per location** (AI heatmap).
- **LTV per customer**.
- **Risk alerts for a specific customer** (drill-down from the AI tab).

---

## 10. Profile inconsistency (important)

The initial template had an incorrect profile mapping. The truth, according to `DropdownProfile.jsx#returnProfileLabel`, is:

| profile | Role |
|--------:|-----|
| 1 | Superuser |
| 2 | Company |
| 3 | Business / Owner |
| 4 | Manager (local admin) |
| 5 | Barber Commission |
| 6 | Barber Rent |
| 7 | Front Desk (receptionist) |

The template is already corrected. **The docs created in the first pass of agents may have the old mapping** (Owner=1, Admin=2, …). When opening a doc, verify against this table and correct on the spot.

See [[User Profiles & Permissions]].
