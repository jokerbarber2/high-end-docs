# Service Form

## Ruta

`/services/create` — creación
`/services/edit/:id` — edición

## Funcional

### Descripción
Wizard/tabs para crear o editar un servicio individual. La estructura de tabs cambia según haya sucursal seleccionada: sin sucursal (business admin) muestra **General → Locations**; con sucursal muestra **General → Team → Advanced**.

### Flujos
1. Se renderiza `HeaderEditScreen` con opción de cancelar (modal de confirmación).
2. Usuario completa la tab General (nombre, descripción, categoría, precio, duración, imagen, color, visibilidad, taxes).
3. En modo business (sin `locationId`) sigue **Locations**: selecciona en qué sucursales estará disponible.
4. En modo local admin (con `locationId`) sigue **Team** (barberos habilitados) y luego **Advanced** (recursos, buffer time, add-ons, restricciones).
5. Botón inferior actúa como "Continue" si no es el último tab y como "Save" en el último. En edición siempre dice "Save" y envía todo con prefijo `SEND|<random>`.
6. Al guardar: `POST app/service` (crear) o `PUT app/service/:id` (editar). Redirige a `/services` con `state.screen = 1`.

**Flujos alternativos / edge cases**
- El cuerpo del request se arma según `app.locationId` y `app.profile`:
  - Con locationId: `{services_form, services_team_form, services_advance_form}`.
  - Business admin (locationId vacío, profile 1-3): `{services_form, services_location_form}`.
- Cambio dinámico de screens si el usuario cambia de sucursal a mitad de creación (efecto de `useEffect`).
- `maxIndex` controla el tab más avanzado alcanzado para permitir volver sin perder datos.

### Roles con acceso
- Requiere `create` o `update` en `app.permissions["services"]`.
- **Owner/Admin/Manager** — sí.
- **Barber** — normalmente no.

### Sub-funcionalidades / acciones
- Tab General: datos base del servicio.
- Tab Locations (sin sucursal): asignación multi-sucursal con precio/duración por sucursal.
- Tab Team (con sucursal): barberos que ofrecen el servicio.
- Tab Advanced: recursos, add-ons, buffer time.
- Botón Cancel con modal de confirmación.

---

## Técnico

### Componentes
- `src/components/Migrar/screens/Services/ServicesForm/ServicesFormsTabs.jsx` — contenedor tabs + envío general.
- `src/components/Migrar/screens/Services/ServicesForm/ServicesForm.jsx` — tab General.
- `src/components/Migrar/screens/Services/ServicesForm/ServicesLocationForm.jsx` — tab Locations.
- `src/components/Migrar/screens/Services/ServicesForm/ServicesTeamForm.jsx` — tab Team.
- `src/components/Migrar/screens/Services/ServicesForm/ServicesAdvancedForm.jsx` — tab Advanced.
- `src/components/Migrar/screens/Services/ServicesForm/InternServiceBarber.jsx` / `InternTeamServiceBarber.jsx` — sub-selectores internos.
- `src/components/Migrar/HeaderScreen/HeaderEditScreen.jsx` — cabecera con cancel.
- `src/components/atoms/Tabs/TabsNavigationForm.jsx` — navegación tipo wizard.

### Estado y contextos
- `useState`: `index`, `maxIndex`, `maxIndexForm`, `sendForm`, `sendData`, `serviceId`, `serviceLocationId`, `generalForm`, `locationForm`, `teamForm`, `advanceForm`, `actions`, `screens`.
- `useContext(AppContext)` — `app.locationId`, `app.profile`.
- `useMemo` (`actionCalculate`) recalcula la estructura de tabs cuando cambia perfil o sucursal.
- `react-hook-form` (dentro de cada subformulario) para validaciones.

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| POST | `app/service` | Crear | Body con `services_form` + los tabs correspondientes. |
| PUT | `app/service/:id` | Editar | Idem. |

### Dependencias externas
- `react-hook-form`, `react-i18next`, MUI.

### Notas de implementación
- El patrón `sendForm = "SEND|" + random` en modo edición fuerza que todos los subforms se envíen a la vez sin importar el tab activo.
- `setServiceLocationId` se propaga desde `ServicesForm` hacia el padre para que Team/Advanced sepan a qué `servicelocation_id` referirse.
- Enlaces cruzados: [[Services List]], [[Service View]], [[Service Combos]].
