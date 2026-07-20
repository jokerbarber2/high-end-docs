# Services List

## Ruta

`/services`

## Funcional

### Descripción
Pantalla principal del módulo de servicios. Contiene tres tabs (Categorías, Servicios, Combos) y un `HeaderScreen` con acciones contextuales para crear servicios/categorías/combos, activar servicios en la sucursal y reordenar el line up.

### Flujos
1. Al entrar se cargan los servicios (`GET services`), las categorías (dentro de la tab de categorías) y los combos (`GET services-combo?service_combo=1`).
2. El usuario ve las tabs: **Categorías** (por defecto), **Servicios**, **Combos**. La tab activa se controla por `location.state.screen`.
3. Cada tab tiene filtro por ubicación (solo si `app.locationId === ""`), filtro por categoría y buscador por texto.
4. Botón `+` del header muestra opciones dinámicas: Create service, Create category, Create combo, Booking line up, Activate service.
5. Acciones por fila: view (`/services/view/:id`), update (`/services/edit/:id`), delete (modal confirmación), active/inactive (toggle).

**Flujos alternativos / edge cases**
- Si `app.locationId !== ""` (sucursal seleccionada) aparecen las acciones Booking Line up y Activate Service.
- Si la lista está vacía se muestra `EmptyState` con CTA para crear el primer servicio.
- Delete abre `CentralModal` de confirmación y ejecuta `DELETE services/:id`.
- Cambiar estado active/inactive usa `PUT services/:id` con `{action:'updateStatus', status: 0|1}`.
- Búsqueda por servicio: nombre, id, descripción, precio, categoría.

### Roles con acceso
Todos los perfiles con `view` en `app.permissions["services"]`. Botones ocultos según permisos:
- **Owner / Admin / Manager (1/2/3/4)** — CRUD completo.
- **Receptionist (7)** — según permisos configurados.
- **Barber (5/6)** — normalmente solo `view` o sin acceso.

### Sub-funcionalidades / acciones
- Tab "Categorías" — ver [[Services Categories]] (embebido).
- Tab "Servicios" — listado principal en `DataTable`.
- Tab "Combos" — listado de combos, ver [[Service Combos]].
- Crear servicio, categoría, combo (según permisos).
- Ir a Booking Line up ([[Services Lineup]]) o Categories Booking Line up ([[Categories Booking Lineup]]).
- Activar/desactivar servicios por sucursal ([[Activate Service (Location)]]).

---

## Técnico

### Componentes
- `src/components/Migrar/screens/Services/ServicesList/ServicesTabs.jsx` — contenedor con `HeaderScreen` + `TabsNavigationsList`.
- `src/components/Migrar/screens/Services/ServicesList/Services.jsx` — tab "Servicios" (tabla).
- `src/components/Migrar/screens/Services/ServicesList/ServicesCombo.jsx` — tab "Combos" (tabla).
- `src/components/Migrar/screens/Services/ServicesCategories/ServicesCategories.jsx` — tab "Categorías" (cards).
- `src/components/atoms/Tabs/TabsNavigationsList.jsx` — navegación de tabs.
- `src/components/Migrar/HeaderScreen/HeaderScreen.jsx` — cabecera.
- `react-data-table-component` para las tablas.

### Estado y contextos
- `useState`: `options` (acciones del header), `data`, `dataFilter`, `filters` (categories/taxes), `filterText`, `openModal`, `selectedId`, `locations`, `menus`, `permissions`, `showResult`.
- `useContext(AppContext)` — `app.permissions`, `app.locationId`, `app.locations`, `app.profile`, `app.menus`.
- Hooks: `useFetch` (`api.get`, `api.put`, `api.deleteMethod`), `HandlerApp` (loader, actions2, ChipActive, formatCurrency, tableRowEditProps).
- `useLocation()` para leer `screen` inicial.

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| GET | `services` | On mount tab Services | Lista servicios (o filtrada por sucursal desde AppContext). |
| GET | `services/services-locations/filter?location_id=&service_combo=0` | Cambiar filtro de ubicación en tab Services | Devuelve `servicelocation_active`. |
| GET | `services-combo?service_combo=1` | On mount tab Combos | Lista combos. |
| GET | `services/services-locations/filter?service_combo=1` | Filtro ubicación tab Combos | — |
| PUT | `services/:id` | Toggle active/inactive | Body `{action:'updateStatus', status}`. |
| DELETE | `services/:id` | Confirmar borrado | — |

### Dependencias externas
- `react-data-table-component`, `react-i18next`, MUI (indirecto vía `HeaderScreen`).

### Notas de implementación
- La tab combos usa `DELETE services/:id` (no `services-combo/:id`), heredado del backend unificado.
- Cada listado replica la lógica de filtro/búsqueda; podría extraerse a un hook común.
- Enlaces cruzados: [[Service Form]], [[Service View]], [[Service Combos]], [[Services Categories]], [[Services Lineup]], [[Categories Booking Lineup]], [[Activate Service (Location)]].
