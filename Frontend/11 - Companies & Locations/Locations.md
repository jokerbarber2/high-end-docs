# Locations

## Ruta

`/companies/locations`

## Funcional

### Descripción
Listado de sucursales (locations) del negocio. Cada sucursal se asocia a una empresa y almacena datos de dirección, contacto, idioma, moneda, zona horaria y galería.

### Flujos
1. Al entrar carga `GET companies/locations` y renderiza `TableLocations`.
2. `HeaderScreen` con botón "Create location" (visible si el usuario tiene `create` en `companies/locations`).
3. Acciones por fila: view, update, delete, active/inactive, refresh.
4. Búsqueda por id, nombre, empresa, país o dirección.

**Flujos alternativos / edge cases**
- Los filtros por empresa y país se calculan pero no se aplican por defecto en el UI actual.
- Delete requiere confirmación en la propia lógica del handler.

### Roles con acceso
- `companies/locations` en `app.permissions`.

### Sub-funcionalidades / acciones
- Crear sucursal → [[Location Form]].
- Ver → [[Location View]].
- Editar → [[Location Form]].
- Activar / Desactivar (endpoint dedicado).
- Eliminar.

---

## Técnico

### Componentes
- `src/components/Migrar/screens/Locations/NewLocations.jsx` — pantalla principal.
- `src/components/Migrar/screens/Locations/TableLocations.jsx` — tabla.
- `src/components/Migrar/HeaderScreen/HeaderScreen.jsx`.

### Estado y contextos
- `useState`: `data`, `permissions`, `menus`, `filters` (country/company), `internData`, `filterText`.
- `useContext(AppContext)` — `app.permissions`, `app.menus`.
- Hooks: `useFetch`, `HandlerApp`.

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| GET | `companies/locations` | On mount | — |
| PUT | `companies/locations/:id` | Active/inactive (desde la tabla) | Body `{action:'updateStatus', status}`. |
| DELETE | `companies/locations/:id` | Delete | — |

### Dependencias externas
- `react-data-table-component`, `react-i18next`.

### Notas de implementación
- La pantalla se llama `NewLocations` (versión iterada). El archivo original quedó reemplazado.
- Enlaces cruzados: [[Location Form]], [[Location View]], [[Companies]].
