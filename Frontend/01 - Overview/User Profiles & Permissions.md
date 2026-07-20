---
title: User Profiles & Permissions
tags: [barberlytics, frontend, overview, overview]
updated: 2026-07-20
type: overview
---
# User Profiles & Permissions

> Profiles and permissions system: which profile each number is, and how access to modules and features is controlled.

## Route

`internal` — `AppContext.app.profile`, `AppContext.app.permissions`, endpoint `POST /menu`.

## Description

Each logged-in user has a `profile` (int 1..7) and a `permissions` map of the form `{ "<module>": ["view","create","update","delete", ...] }`. Components filter content by both: most UI gates are by `profile`, while the CRUD buttons (view/edit/delete) are filtered by `permissions`.

## Profiles

The IDs and labels are seen in `components/Migrar/HeaderScreen/DropdownProfile.jsx#returnProfileLabel`:

| ID | i18n constant | English name | Functional role |
|----|-------------------|---------------|---------------|
| 1 | `userSuperuser` | Superuser | Internal super-administrator (Barberlytics team). |
| 2 | `userCompany` | Company | Corporate level — can have multiple businesses (owners) underneath. |
| 3 | `userBusiness` | Business | Functional **"Owner"**. The owner of the company/barbershop. |
| 4 | `userManager` | Manager | Manager of a location (not the owner). |
| 5 | `userBarberCommission` | Barber commission | Barber working on commission. |
| 6 | `userBarberRent` | Barber rent | Self-employed barber renting a chair. |
| 7 | `userFrontDesk` | Front desk | Receptionist. |

> **Important — discrepancy with the template**: the `_TEMPLATE.md` template describes the profiles as `Owner=1, Admin=2, Manager=3, Receptionist=4, Barber=5, Barber self-employed=6`. The reality in the code is the table above: `1=Superuser, 2=Company, 3=Business/Owner, 4=Manager, 5=Barber Commission, 6=Barber Rent, 7=Front Desk`. **When filling out feature templates, map the template's profiles to the correct real ID.** See the "Template ↔ code mapping" section below.

## Template ↔ code mapping

| Template | Real ID | Notes |
|----------|---------|-------|
| Owner | **3** (Business) | The owner of the individual barbershop. Profile 2 (Company) would be a corporate "super-owner". |
| Admin | **2** (Company) or 4 (Manager) | Depends on the scope. In practice, whoever administers the business is 3 (Business); a "corporate admin" is 2. |
| Manager | **4** | Matches. |
| Receptionist | **7** (Front desk) | Careful! The template says 4, but in the code 4 is Manager and 7 is Front desk. |
| Barber | **5** (Commission) | Matches. |
| Barber (self-employed) | **6** (Rent) | Matches. |

## `app.profile`

Set by:
- `Init.returnInitInfo` from `localStorage.profile` (int).
- `DropdownProfile.setProfile(profileId)` when the user switches among available profiles (`app.profiles`).

Consumed by UI gates. Representative examples:

- `components/Migrar/screens/Dashboard/DashboardTabs.jsx`
  ```js
  const isBarberProfile = app.profile === 5 || app.profile === 6;
  ```
- `components/Migrar/screens/Dashboard/Home.jsx` — same pattern.
- `components/Migrar/screens/Settings/SettingsScreen.jsx`
  ```js
  (app.profile === 1 || app.profile === 2) && ...    // super/company only
  (app.profile === 3 || app.profile === 4) && ...    // owner/manager
  app.profile === 3 && ...                            // owner-only (delete account)
  ```
- `components/Migrar/screens/Calendar/CalendarBarber.jsx`
  ```js
  if (app.profile === 3 || app.profile === 4 || app.profile === 7) { ... }
  ```
  (Owner + Manager + Front desk).
- `components/Migrar/screens/Calendar/CalendarScreen.jsx`
  ```js
  if (app.profile === 5 || app.profile === 6) { ... }
  ```
- `components/Migrar/HeaderScreen/DropdownProfile.jsx`
  ```js
  if (profileId > 3) { ... } // "below owner" → forces having a location selected
  ```
- `components/Migrar/componentes/FilterDashboard/FilterDashboard.jsx`
  ```js
  const isBarberProfile = app.profile === 5 || app.profile === 6;
  ```

### The `isBarberProfile` idiom

It is not a shared helper — it is redefined inline in several components (`DashboardTabs.jsx`, `Home.jsx`, `FilterDashboard.jsx`) always as `app.profile === 5 || app.profile === 6`. Consider centralizing it in a `utils/` helper or an `AppContext` selector.

## `app.permissions`

Filled in `Init.processingMenu` with the `POST /menu` response. Each menu entry brings:

- `menu_children_action` — the module key (e.g. `"customers"`, `"companies/locations"`, `"team/barbers"`).
- `permissions` — a string of permissions separated by `|` (e.g. `"view|create|update|delete"`).

The result is an object:

```js
app.permissions = {
    "customers":            ["view","create","update","delete"],
    "companies/locations":  ["view"],
    "services":             ["view","update"],
    // ...
};
```

### Consumption

- **In the side menu** (`components/organisms/Aside.jsx`):
  ```jsx
  app.permissions["companies"]?.includes("view") && <NavLink to="/companies">...
  ```
- **In listings** (with `HandlerApp.actions` / `actions2` / `actionsCustomers`): receives `app.permissions["<module>"]` and renders only the view/update/delete buttons the permission includes.
- **In forms** to disable submit / show read-only mode based on `permissions.includes("update")`.
- **In `HandlerApp.tableRowEditProps`**: only adds click-to-edit if `permissions.includes("update")`.

## How to block a whole screen

There is no `<ProtectedRoute/>`. The real pattern:

1. The backend does not include the menu entry if the user lacks the permission → `app.permissions[<module>]` stays `undefined` → the `NavLink` does not appear in the aside.
2. If the user navigates to the direct URL anyway, most screens do `api.get("...")`; if the backend responds `code === "0001"`, the `useFecth.js` interceptor shows a Swal "Not permission" and navigates to `/`.
3. Profile gates (e.g. `if (app.profile !== 3) nav("/")`) are rarer and applied on very specific screens (e.g. delete account).

## Locations

- `app.locationId` (int) — the current location, persisted in `localStorage.locationId`.
- `app.locations` (array) — the locations visible to the user, obtained with `GET /companies/locations/location-by-user` (see `DropdownProfile.reloadLocations`).
- For profiles **> 3** (manager, barber, front desk), `reloadLocations` forces having a `locationId` at all times (it assigns the first one if there was none).
- Owners (profile 3) can operate with `locationId === ""` (a consolidated view) — see `BusinessDetailsScreen.jsx`, `BarberScreen.jsx`, `ManagersScreen.jsx`.

## Quick examples

Roles with access to Delete Account (`SettingsScreen`):
- Owner-mode (profile 3): "Owner delete" title with subscription warnings.
- Others: standard title.

Roles redirected to `/calendar` on login:
- Barbers (profiles 5 and 6). Owners and managers go to `/`.

## Notes / findings

- **Template vs code discrepancy** (see the "Mapping" section). It is the most common source of confusion when documenting features.
- **`isBarberProfile` duplicated** across several components — extract it into a helper.
- Profile 7 (Front desk) appears in few gates but exists (`CalendarBarber.jsx`, `CalendarTeam.jsx` treat it as owner/manager for calendar purposes). Review whether the `userFrontDesk` label is needed in all profile pickers.
- The `code === "0001"` for "no permission" is the only global gate — any endpoint can return it and `useFecth` handles it consistently.

## Links

- `[[Global State & Contexts]]`
- `[[Services Layer]]`
- `[[Routing]]`
