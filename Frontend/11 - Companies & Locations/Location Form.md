# Location Form

## Ruta

`/companies/locations/create` — creación
`/companies/locations/edit/:id` — edición

## Funcional

### Descripción
Formulario robusto para crear/editar una sucursal. Recoge datos legales, geográficos, de contacto, configuración regional (idioma, moneda, zona horaria) y galería de fotos.

### Flujos
1. Al montar carga `GET companies/locations/params` con listas: companies, countries, currencies, languages, timezones.
2. Si hay `:id` carga `GET companies/locations/:id` y rellena.
3. Selección país → dispara estados; selección estado → dispara ciudades (via `HandlerCountriesStatesCities`).
4. Usuario completa: nombre, nombre legal, tax_id, empresa, país/estado/ciudad, dirección, código postal, teléfono, descripción, idioma, moneda, zona horaria, imagen, galería.
5. Submit: `POST companies/locations` o `PUT companies/locations/:id`. Redirige al listado.
6. Cancel: modal de confirmación via `HeaderEditScreen`.

**Flujos alternativos / edge cases**
- Sube imagen principal (`BoldUploadImage`) y galería adicional (`UploadGallery`).
- Puede actualizar el `app.locationId` en el contexto (uso de `setApp` importado).

### Roles con acceso
- `create`/`update` en `app.permissions["companies/locations"]`.

### Sub-funcionalidades / acciones
- Cascada país/estado/ciudad.
- Selección de zona horaria con formato local.
- Subida de imagen principal + galería.
- Guardar / Cancelar.

---

## Técnico

### Componentes
- `src/components/Migrar/screens/Locations/NewLocationsForm.jsx` — form.
- `src/components/Migrar/HeaderScreen/HeaderEditScreen.jsx`.
- Inputs: `InputTextValidate`, `InputPhone`, `InputSelect`, `BoldSelectValidated`.
- `src/components/Migrar/BoldUploadImage/BoldUploadImage.jsx`.
- `src/components/Migrar/componentes/files/UploadGallery.jsx`.
- `src/utils/handlerCountriesStatesCities.js` — cascada geográfica.

### Estado y contextos
- `useState`: `companies`, `currencies`, `languages`, `countries`, `states`, `cities`, `country`, `state`, `city`, `timezones`, `formData` (nombre, legal, tax_id, ubicación, contacto, config regional, imagen, galería).
- `useContext(AppContext)` — `app`, `setApp`.
- `react-hook-form`.
- Hooks: `useFetch`, `HandlerApp`.

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| GET | `companies/locations/params` | On mount | Params: companies, countries, currencies, languages, timezones. |
| GET | `companies/locations/:id` | Editar | — |
| POST | `companies/locations` | Crear | — |
| PUT | `companies/locations/:id` | Editar | — |

### Dependencias externas
- MUI (`Divider`), `react-hook-form`, `react-i18next`.

### Notas de implementación
- La configuración regional (idioma, moneda, timezone) afecta al calendario y a los reportes.
- Enlaces cruzados: [[Locations]], [[Location View]], [[Companies]].
