# Service View

## Ruta

`/services/view/:id`

## Funcional

### Descripción
Detalle de un servicio individual con tabs por sección. Igual que el formulario, la estructura cambia según haya sucursal seleccionada.

### Flujos
1. Se carga la data del servicio (`GET services/:id`) para la tab General.
2. Se muestran las tabs:
   - Sin sucursal (business admin, profile 3): **General** y **Locations**.
   - Con sucursal: **General**, **Team**, **Advanced**.
3. `HeaderViewScreen` muestra acciones: Update (navega a edit) y Delete (modal + `DELETE services/:id`).
4. Botón "Back" vuelve a `/services` en la tab Services (`state.screen = 1`).
5. Cambio de tab por URL: `?tab=n` o param `:screen`.

**Flujos alternativos / edge cases**
- Delete elimina y navega de vuelta al listado.
- La navegación entre tabs actualiza `serviceLocationId` que luego alimenta Team y Advanced.

### Roles con acceso
- Requiere `view` en `services`. Update/Delete requieren `update`/`delete`.

### Sub-funcionalidades / acciones
- Tab General (`ServicesView`): imagen, nombre, categoría, precio, duración, descripción, visibilidad.
- Tab Team (`ServicesViewTeam`): barberos asignados.
- Tab Advanced (`ServicesViewAdvance`): recursos, buffer time, add-ons.
- Tab Locations (`ServicesViewLocations`): sucursales activas.
- Delete servicio.

---

## Técnico

### Componentes
- `src/components/Migrar/screens/Services/ServicesView/ServicesViewTabs.jsx` — contenedor tabs.
- `src/components/Migrar/screens/Services/ServicesView/ServicesView.jsx` — tab General.
- `src/components/Migrar/screens/Services/ServicesView/ServicesViewTeam.jsx` — tab Team.
- `src/components/Migrar/screens/Services/ServicesView/ServicesViewAdvance.jsx` — tab Advanced.
- `src/components/Migrar/screens/Services/ServicesView/ServicesViewLocations.jsx` — tab Locations.
- `src/components/Migrar/HeaderScreen/HeaderViewScreen.jsx` — cabecera con back + acciones.
- `src/components/atoms/Tabs/TabsNavigationsList.jsx` — tabs.
- `src/components/atoms/CentralModal/CentralModal.jsx` — confirmación de delete.

### Estado y contextos
- `useState`: `options`, `actions`, `activeTab`, `openModal`, `serviceLocationId`.
- `useContext(AppContext)` — `app.permissions`, `app.profile`, `app.locationId`.
- `useParams` (`id`, `screen`), `useSearchParams` (`tab`).
- Hooks: `useFetch`, `HandlerApp`.

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| GET | `services/:id` | On mount | Trae `service_*` y `servicelocation_id`. |
| DELETE | `services/:id` | Confirmar delete | Redirige a `/services` (screen 1). |

### Dependencias externas
- `react-i18next`, MUI.

### Notas de implementación
- `ServicesView` propaga `servicelocation_id` al padre para que las siguientes tabs (Team, Advanced) puedan hacer sus requests parametrizadas.
- Business admin sin sucursal usa perfil == 3 y ve la tab Locations en lugar de Team/Advanced.
- Enlaces cruzados: [[Services List]], [[Service Form]], [[Service Combos]].
