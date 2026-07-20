# Customers List

## Ruta

`/customers`

## Funcional

### Descripción
Listado principal de clientes de la barbería. Permite ver todos los clientes con métricas clave (LTV, tipo, appointments), filtrarlos por segmento de comportamiento, buscar, importarlos masivamente vía Excel y exportarlos.

### Flujos
1. Al entrar, se cargan todos los clientes del negocio/ubicación desde `GET customers`.
2. El usuario ve una tabla con foto, nombre, ubicación, tipo (chip color), LTV, teléfono, email, número de appointments y acciones.
3. Un `NavbarFilter` superior permite filtrar por tipo: All, New, Retention, Repeat, VIP, Pre-churn, Churn, Recovered, Block.
4. Buscador por texto (id, nombre, teléfono, ubicación o email).
5. Botón "Create" abre `/customers/create`. Acción "view" navega a `/customers/:id`, "update" a `/customers/edit/:id`, "delete" abre modal de confirmación.

**Flujos alternativos / edge cases**
- Sin datos: muestra `EmptyState` con CTA de crear cliente.
- Import Clients: navega a `/customers/import` (requiere permiso `import`).
- Export Clients: descarga xlsx desde `download-customers?filter={customerType}` respetando el filtro activo (requiere `download`).
- Delete: confirma via `CentralModal` y llama `DELETE customers/:id`.

### Roles con acceso
Depende de `app.permissions["customers"]`. Todos los perfiles pueden ver si tienen `view`. Botones y acciones se ocultan si no hay `create`/`update`/`delete`/`import`/`download` en su perfil.

- **Owner** (profile 1/3) — sí (por defecto CRUD completo).
- **Admin** (profile 2/4) — sí.
- **Manager** (profile 4) — sí.
- **Receptionist** (profile 7) — sí (frecuente).
- **Barber commission** (profile 5) — parcial (según permisos configurados).
- **Barber rent** (profile 6) — parcial.

### Sub-funcionalidades / acciones
- Filtrar por tipo de cliente (chip).
- Buscar por texto (Enter o botón Search).
- Import (navega a wizard de importación).
- Export (descarga blob xlsx aplicando filtro actual).
- Crear cliente.
- Ver, editar, eliminar cliente.

---

## Técnico

### Componentes
- `src/components/Migrar/screens/Customers/Customers.jsx` — pantalla principal.
- `src/components/Migrar/HeaderScreen/HeaderScreen.jsx` — cabecera con título, descripción y acciones (import/export/create).
- `src/components/Migrar/componentes/filter/NavbarFilter.jsx` — filtro por tipo.
- `src/components/Migrar/componentes/emptyState/EmptyState.jsx` — estado vacío.
- `src/components/atoms/CentralModal/CentralModal.jsx` + `CentralModalBody` — modal de confirmación de eliminación.
- `react-data-table-component` `DataTable` — tabla con paginación.

### Estado y contextos
- `useState`: `data`, `dataFilter`, `actions`, `permissions`, `customerType`, `filterText`, `optionsVisible`, `id`, `filterOption`, `showResult`, `resetPaginationToggle`.
- `useContext(AppContext)` — para `app.permissions`, `app.profile`, `app.company`, `app.locationId`.
- Hooks: `useFetch()` (api.get / api.deleteMethod), `HandlerApp()` (loader, chips, response handling, `actionsCustomers`, `tableRowEditProps`).

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| GET | `customers` | On mount | Lista de clientes. |
| DELETE | `customers/:id` | Confirmar borrado | Elimina cliente. |
| GET | `${env.urlBackend}/download-customers?filter={type}` | Acción Export | Devuelve blob xlsx. Usa `fetch` directo con headers `Authorization`, `Profile`, `Company`, `Location`. |

### Dependencias externas
- `react-data-table-component` para la tabla.
- `react-i18next` para traducciones (`customers.*`).
- Descarga de archivos vía `URL.createObjectURL(blob)`.

### Notas de implementación
- El filtro `filter_options` está duplicado en el componente (uno en `useEffect` y otro como constante); considerar consolidar.
- Al aplicar búsqueda se respeta el `customerType` activo.
- La lógica de `handleResponse` para descargas admite JSON, HTML y xlsx; lanza error para otros tipos.
- Enlaces cruzados: [[Customer Form]], [[Customer View (Tabs)]], [[Import Customers]], [[Customer Family (Known)]].
