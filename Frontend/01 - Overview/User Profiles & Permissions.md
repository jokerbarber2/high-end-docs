# User Profiles & Permissions

> Sistema de perfiles y permisos: qué perfil es cada número, cómo se controla el acceso a módulos y funcionalidades.

## Ruta

`interno` — `AppContext.app.profile`, `AppContext.app.permissions`, endpoint `POST /menu`.

## Descripción

Cada usuario logueado tiene un `profile` (int 1..7) y un mapa `permissions` de la forma `{ "<module>": ["view","create","update","delete", ...] }`. Los componentes filtran contenido por ambos: la mayoría de los gates de UI son por `profile`, mientras los botones CRUD (view/edit/delete) se filtran por `permissions`.

## Perfiles

Los IDs y labels se ven en `components/Migrar/HeaderScreen/DropdownProfile.jsx#returnProfileLabel`:

| ID | Constante en i18n | Nombre inglés | Rol funcional |
|----|-------------------|---------------|---------------|
| 1 | `userSuperuser` | Superuser | Superadministrador interno (equipo Barberlytics). |
| 2 | `userCompany` | Company | Nivel corporativo — puede tener múltiples businesses (owners) debajo. |
| 3 | `userBusiness` | Business | **"Owner"** funcional. Es el dueño de la empresa/barbería. |
| 4 | `userManager` | Manager | Manager de una sucursal (no owner). |
| 5 | `userBarberCommission` | Barber commission | Barbero que trabaja por comisión. |
| 6 | `userBarberRent` | Barber rent | Barbero self-employed que renta silla. |
| 7 | `userFrontDesk` | Front desk | Recepcionista. |

> **Importante — discrepancia con el template**: el template `_TEMPLATE.md` describe los perfiles como `Owner=1, Admin=2, Manager=3, Receptionist=4, Barber=5, Barber self-employed=6`. La realidad del código es la tabla de arriba: `1=Superuser, 2=Company, 3=Business/Owner, 4=Manager, 5=Barber Commission, 6=Barber Rent, 7=Front Desk`. **Al llenar plantillas de features, mapear los perfiles del template al ID real correspondiente.** Ver sección "Mapeo template ↔ código" abajo.

## Mapeo template ↔ código

| Template | ID real | Notas |
|----------|---------|-------|
| Owner | **3** (Business) | El owner de la barbería individual. Perfil 2 (Company) sería un "super-owner" corporativo. |
| Admin | **2** (Company) o 4 (Manager) | Depende del alcance. En la práctica quien administra el negocio es el 3 (Business); un "admin corporate" es el 2. |
| Manager | **4** | Coincide. |
| Receptionist | **7** (Front desk) | ¡Cuidado! El template dice 4, pero en el código el 4 es Manager y el 7 es Front desk. |
| Barber | **5** (Commission) | Coincide. |
| Barber (self-employed) | **6** (Rent) | Coincide. |

## `app.profile`

Setado por:
- `Init.returnInitInfo` desde `localStorage.profile` (int).
- `DropdownProfile.setProfile(profileId)` cuando el usuario cambia entre perfiles disponibles (`app.profiles`).

Consumido por gates de UI. Ejemplos representativos:

- `components/Migrar/screens/Dashboard/DashboardTabs.jsx`
  ```js
  const isBarberProfile = app.profile === 5 || app.profile === 6;
  ```
- `components/Migrar/screens/Dashboard/Home.jsx` — igual patrón.
- `components/Migrar/screens/Settings/SettingsScreen.jsx`
  ```js
  (app.profile === 1 || app.profile === 2) && ...    // sólo super/company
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
  if (profileId > 3) { ... } // "inferiores a owner" → obliga a tener location seleccionada
  ```
- `components/Migrar/componentes/FilterDashboard/FilterDashboard.jsx`
  ```js
  const isBarberProfile = app.profile === 5 || app.profile === 6;
  ```

### Idiom `isBarberProfile`

No es un helper compartido — está redefinido inline en varios componentes (`DashboardTabs.jsx`, `Home.jsx`, `FilterDashboard.jsx`) siempre como `app.profile === 5 || app.profile === 6`. Consider centralizar en un helper de `utils/` o en un selector de `AppContext`.

## `app.permissions`

Se llena en `Init.processingMenu` con la respuesta del `POST /menu`. Cada entrada de menú trae:

- `menu_children_action` — la clave del módulo (ej. `"customers"`, `"companies/locations"`, `"team/barbers"`).
- `permissions` — string con permisos separados por `|` (ej. `"view|create|update|delete"`).

El resultado es un objeto:

```js
app.permissions = {
    "customers":            ["view","create","update","delete"],
    "companies/locations":  ["view"],
    "services":             ["view","update"],
    // ...
};
```

### Consumo

- **En el menú lateral** (`components/organisms/Aside.jsx`):
  ```jsx
  app.permissions["companies"]?.includes("view") && <NavLink to="/companies">...
  ```
- **En listados** (con `HandlerApp.actions` / `actions2` / `actionsCustomers`): recibe `app.permissions["<module>"]` y renderiza sólo los botones view/update/delete que el permiso incluye.
- **En formularios** para deshabilitar submit / mostrar modo readonly según `permissions.includes("update")`.
- **En `HandlerApp.tableRowEditProps`**: sólo agrega click-to-edit si `permissions.includes("update")`.

## Cómo bloquear una pantalla completa

No hay un `<ProtectedRoute/>`. El patrón real:

1. El backend no incluye la entrada de menú si el usuario no tiene el permiso → `app.permissions[<module>]` queda `undefined` → el `NavLink` no aparece en el aside.
2. Si el usuario navega a la URL directa igualmente, la mayoría de pantallas hacen `api.get("...")`; si el backend responde `code === "0001"`, el interceptor de `useFecth.js` muestra Swal "Not permission" y navega a `/`.
3. Los gates por perfil (ej. `if (app.profile !== 3) nav("/")`) son más raros y se aplican en pantallas muy específicas (ej. delete account).

## Locations

- `app.locationId` (int) — sucursal actual, persistida en `localStorage.locationId`.
- `app.locations` (array) — sucursales visibles para el usuario, obtenidas con `GET /companies/locations/location-by-user` (ver `DropdownProfile.reloadLocations`).
- Para perfiles **> 3** (manager, barber, front desk) `reloadLocations` fuerza a tener siempre una `locationId` (asigna la primera si no había).
- Owners (perfil 3) pueden operar con `locationId === ""` (vista consolidada) — ver `BusinessDetailsScreen.jsx`, `BarberScreen.jsx`, `ManagersScreen.jsx`.

## Ejemplos rápidos

Roles con acceso a Delete Account (`SettingsScreen`):
- Owner-mode (profile 3): título "Owner delete" con warnings de subscripción.
- Otros: título estándar.

Roles que redirigen a `/calendar` al login:
- Barbers (profile 5 y 6). Owners y managers van a `/`.

## Notas / hallazgos

- **Discrepancia template vs código** (ver sección "Mapeo"). Es la fuente más común de confusión al documentar features.
- **`isBarberProfile` duplicado** en varios componentes — extraer a helper.
- Perfil 7 (Front desk) aparece en pocos gates pero existe (`CalendarBarber.jsx`, `CalendarTeam.jsx` lo tratan como owner/manager para efectos del calendario). Revisar si se necesita el label `userFrontDesk` en todos los pickers de perfil.
- El `code === "0001"` para "no permission" es el único gate global — cualquier endpoint puede devolverlo y el `useFecth` lo maneja consistentemente.

## Enlaces

- `[[Global State & Contexts]]`
- `[[Services Layer]]`
- `[[Routing]]`
