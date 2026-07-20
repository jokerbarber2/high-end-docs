# Service Combos

## Ruta

`/services/combo/create` — creación
`/services/combo/edit/:id` — edición
`/services/combo/view/:id` — visualización
Listado dentro del tab "Combos" de [[Services List]].

## Funcional

### Descripción
Los combos son servicios compuestos por varios sub-servicios (ej: corte + barba). Compartimentan la misma tabla `services` en backend con `service_combo = 1`. La UI reutiliza en su mayoría los mismos tabs y componentes de [[Service Form]] / [[Service View]] pero cambia el tab General a uno específico de combos.

### Flujos
1. **Crear combo** (`/services/combo/create`): tabs cambian según sucursal:
   - Sin sucursal: **General (combo)** → **Locations**.
   - Con sucursal: **General (combo)** → **Team** → **Advanced (combo)**.
2. En el tab General del combo se seleccionan los servicios que lo componen y su orden.
3. Al guardar se envía a `POST app/service` (backend distingue por bandera de combo) o `PUT app/service/:id`.
4. **Visualización** (`/services/combo/view/:id`): mismas tabs (`ServicesComboGeneralView`, `ServicesViewTeam`, `ServicesComboAdvanceView` o `ServicesViewLocations`).
5. Delete confirma con `CentralModal` y llama `DELETE services/:id`.
6. Redirige a `/services` con `state.screen = 2` (tab Combos).

**Flujos alternativos / edge cases**
- El tab Team se comparte con servicios normales (`ServicesTeamForm` / `ServicesViewTeam`), ya que la asignación de barberos usa el mismo modelo.
- El tab Locations también se reutiliza (`ServicesLocationForm` / `ServicesViewLocations`).

### Roles con acceso
Igual que servicios: `create`/`update`/`delete` en `app.permissions["services"]`.

### Sub-funcionalidades / acciones
- General combo: nombre, categoría, precio, duración, imagen, selección de servicios que componen el combo.
- Advanced combo: recursos y configuración adicional.
- Team: barberos habilitados.
- Locations (business): sucursales donde el combo está disponible.

---

## Técnico

### Componentes
- `src/components/Migrar/screens/Services/ServicesCombo/ServiceComboForms/ServicesComboFormsTabs.jsx` — contenedor form.
- `src/components/Migrar/screens/Services/ServicesCombo/ServiceComboForms/ServicesComboGeneralForm.jsx` — tab General combo.
- `src/components/Migrar/screens/Services/ServicesCombo/ServiceComboForms/ServicesComboAdvanceForm.jsx` — tab Advanced combo.
- `src/components/Migrar/screens/Services/ServicesCombo/ServiceComboViews/ServicesComboViewTabs.jsx` — contenedor view.
- `src/components/Migrar/screens/Services/ServicesCombo/ServiceComboViews/ServicesComboGeneralView.jsx` — vista general.
- `src/components/Migrar/screens/Services/ServicesCombo/ServiceComboViews/ServicesComboAdvanceView.jsx` — vista advanced.
- Reutiliza `ServicesTeamForm`, `ServicesLocationForm`, `ServicesViewTeam`, `ServicesViewLocations`.
- `ServiceComboStyles.css` — estilos específicos.
- `ServicesCombo.jsx` (dentro de `ServicesList/`) — tabla del listado.

### Estado y contextos
Idéntico al de `ServicesFormsTabs`: `index`, `maxIndex`, `sendForm`, `sendData`, `generalForm`, `locationForm`, `teamForm`, `advanceForm`, `serviceId`, `serviceLocationId`.

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| GET | `services-combo?service_combo=1` | Listar combos | En `ServicesCombo.jsx`. |
| GET | `services/:id` | View combo | Trae info y `servicelocation_id`. |
| POST | `app/service` | Crear combo | Body igual que servicio pero con datos de combo. |
| PUT | `app/service/:id` | Editar combo | Idem. |
| DELETE | `services/:id` | Delete combo | — |
| PUT | `services-combo/:id` | Toggle active/inactive | Body `{action:'updateStatus', status}`. |

### Dependencias externas
- `react-hook-form`, `react-i18next`, `react-data-table-component`.

### Notas de implementación
- El listado de combos usa el endpoint `services-combo` con `service_combo=1` pero el delete apunta a `services/:id`. Es intencional: backend comparte la tabla.
- Existe `ServicesComboFormsTabs_eliminar.jsx` en el repo, aparentemente un archivo antiguo — candidato a limpieza (deuda técnica).
- Enlaces cruzados: [[Services List]], [[Service Form]], [[Service View]], [[Services Lineup]].
