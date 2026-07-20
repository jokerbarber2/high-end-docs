# Business Details

## Ruta

`/business-details/:id`

## Funcional

### Descripción
Configuración del negocio (empresa) y sus locaciones: logo, nombre, timezone, formato de hora, día de inicio de semana, horario laboral, días feriados no laborables, links de redes sociales (Website, Instagram, Facebook) y Google Maps por sucursal.

### Flujos
1. Usuario llega desde `SettingsScreen > Business details` con `/business-details/:companyId`.
2. `GET settings/business-details/params` devuelve `timezones`, `time_format`, `days`, `holidays`, `locations`, `languages`.
3. `GET settings/business-details/:id` devuelve los datos actuales.
4. La UI se ramifica:
   - **Owner (profile 3) sin locación o con una sola** — ve `businessInfo` (logo + nombre) + `timeAndCalendar` + `onlineLinks` con `ButtonAddLocation` (múltiples URLs por sucursal).
   - **Profile 4 o (profile 3 con locationId)** — ve `timeAndCalendar` + `onlineLinks` con un solo input `settingbusiness_google_maps_locations` para la sucursal activa.
5. Editar campos y guardar (`POST settings/business-details`):
   - Convierte `settingbusiness_holidays` a `[{name, name_spanish}]`.
   - Convierte `start_hour`/`end_hour` a `YYYY-MM-DD HH:mm` con `moment`.
   - Si hay locación seleccionada, envía `settingbusiness_google_maps: [{location_google_maps, location_id}]`.
6. Al guardar, actualiza `AppContext` con `startHour`, `endHour`, `formatHour` y los persiste en `localStorage`.

**Flujos alternativos / edge cases**
- La comparación de perfiles usa `app.profile === 3` (dueño) con múltiples ramas según cantidad de locaciones.
- Los holidays vienen como JSON string y se parsean en `filterData`.
- No usa Google Places API — el input de Google Maps es solo un textbox que guarda la URL.

### Roles con acceso
- **Owner** (profile 1/2/3 según context) — sí.
- **Manager** (profile 3 con location) — vista reducida.
- **Receptionist** (profile 4) — vista reducida.
- **Barbers** — no.

### Sub-funcionalidades / acciones
- Subir/cambiar logo (`BoldUploadImage`).
- Editar timezone, formato de hora, week start.
- Configurar horas de operación.
- Marcar holidays (multi-select).
- Editar URLs de website, Instagram, Facebook.
- Editar Google Maps link por sucursal.

---

## Técnico

### Componentes
- `src/components/Migrar/screens/Settings/BusinessDetailsScreen.jsx`.
- `src/components/Migrar/BoldUploadImage/BoldUploadImage.jsx`.
- `InputTime`, `InputSelect`, `InputSelectCheck`, `InputTextValidate`.
- `ButtonAddLocation`, `CardBlueMessages`.
- `HeaderViewScreen`.

### Estado y contextos
- `AppContext` — `app.profile`, `app.locationId`, `app.locations`, `setApp` para persistir hora/formato.
- `useForm` con `trigger` y validaciones custom.
- Estado local: `timeZone`, `timeFormat`, `startWeek`, `holidays`, `locations`, `languages`, `form`.
- `moment-timezone` para formateo.

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| GET   | `settings/business-details/params` | On mount | Devuelve catálogos. |
| GET   | `settings/business-details/:id` | Después de params | Config actual. |
| POST  | `settings/business-details` | Al guardar | — |

### Dependencias externas
- `moment-timezone`.
- MUI `Divider`, `react-hook-form`, `react-i18next`.
- **NO** usa Google Maps SDK.

### Notas de implementación
- El input de Google Maps guarda un string libre; el usuario debería pegar el link de Google Maps del negocio.
- Enlaces cruzados: [[Settings Root]], [[Online Booking]], [[Google Maps - Places]].
