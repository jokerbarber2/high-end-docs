# Company Form

## Ruta

`/companies/create` — creación
`/companies/edit/:id` — edición

## Funcional

### Descripción
Formulario simple para crear o editar una empresa. Campos: nombre legal, nombre corto, identificación fiscal, website, teléfono con extensión, cantidad de barberos.

### Flujos
1. Si hay `:id`, `GET companies/:id` pre-llena el formulario.
2. Usuario completa el form (validaciones vía `react-hook-form`).
3. Submit: `POST companies` (crear) o `PUT companies/:id` (editar).
4. Al guardar redirige a `/companies`.

**Flujos alternativos / edge cases**
- El campo teléfono usa `InputPhone` (formateo internacional).
- Sin manejo de imagen/logo en este formulario.

### Roles con acceso
- `create`/`update` en `app.permissions["companies"]`.

### Sub-funcionalidades / acciones
- Cancelar (modal de confirmación via `HeaderEditScreen`).
- Guardar (create/update).

---

## Técnico

### Componentes
- `src/components/Migrar/screens/Companies/CompaniesForm.jsx` — form único.
- `src/components/Migrar/HeaderScreen/HeaderEditScreen.jsx`.
- Inputs: `InputTextValidate`, `InputPhone`.

### Estado y contextos
- `useState`: `formData` (company_name, company_short_name, company_identification, company_website, company_phone, company_ext, company_barbers).
- `react-hook-form` (`register`, `handleSubmit`, `errors`, `setValue`, `control`).
- Hooks: `useFetch`, `HandlerApp`.

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| GET | `companies/:id` | On mount edit | — |
| POST | `companies` | Crear | — |
| PUT | `companies/:id` | Editar | — |

### Dependencias externas
- `react-hook-form`, `react-i18next`.

### Notas de implementación
- Enlaces cruzados: [[Companies]], [[Company View]].
