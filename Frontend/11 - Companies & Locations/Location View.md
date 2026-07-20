# Location View

## Ruta

`/companies/locations/view/:id`

## Funcional

### Descripción
Detalle de una sucursal con toda su información y acciones administrativas (editar, bloquear/desbloquear).

### Flujos
1. `GET companies/locations/:id` al montar.
2. `HeaderViewScreen` con acciones dinámicas:
   - Update location (si permiso `update`).
   - Block/Unlock según `location_active` (si permiso `active`) → `PUT companies/locations/:id/(active|inactive)` con `{location_active: 0|1}`.
3. Renderiza imagen (`RoundImage`), campos (`ViewField`) y tarjeta de info adicional (`CardInfo`).

**Flujos alternativos / edge cases**
- El toggle active/inactive usa endpoints dedicados `/active` y `/inactive` (a diferencia del listado que usa `updateStatus`).
- La acción `active`/`inactive` recarga los datos tras el cambio.

### Roles con acceso
- `companies/locations` en `app.permissions` (view/update/active).

### Sub-funcionalidades / acciones
- Editar sucursal.
- Bloquear/desbloquear sucursal.

---

## Técnico

### Componentes
- `src/components/Migrar/screens/Locations/NewLocationsView.jsx` — pantalla.
- `src/components/Migrar/HeaderScreen/HeaderViewScreen.jsx`.
- `src/components/Migrar/componentes/ViewField.jsx`.
- `src/components/Migrar/componentes/RoundImage.jsx`.
- `src/components/Migrar/componentes/CardInfo.jsx`.

### Estado y contextos
- `useState`: `title`, `location`, `options`.
- `useContext(AppContext)` — `app.permissions`.
- Hooks: `useFetch`, `HandlerApp`.
- `useParams` (`id`).

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| GET | `companies/locations/:id` | On mount / tras toggle | — |
| PUT | `companies/locations/:id/active` | Reactivar | Body `{location_active: 1}`. |
| PUT | `companies/locations/:id/inactive` | Bloquear | Body `{location_active: 0}`. |

### Dependencias externas
- `react-i18next`.

### Notas de implementación
- El toggle usa `PUT` con rutas específicas `active`/`inactive`, distinto del patrón `updateStatus` de otras entidades.
- Enlaces cruzados: [[Locations]], [[Location Form]], [[Companies]].
