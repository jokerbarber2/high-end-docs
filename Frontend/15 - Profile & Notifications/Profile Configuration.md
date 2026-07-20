# Profile Configuration

## Ruta

`/configuration/profile/:id`

## Funcional

### Descripción
Formulario legacy de edición de datos personales del usuario (nombre, segundo nombre, apellidos, sexo, email, teléfono, extensión, fecha de nacimiento, ocupación, estado civil). Se accede por deep-link con el `id` del usuario.

### Flujos
1. Usuario llega a `/configuration/profile/:id`.
2. `GET configuration/profile?action=getParamsUpdate` devuelve catálogos de `sex` y `maritalstatus`.
3. Si `id` está presente: `GET configuration/profile/:id` prellena el form.
4. Usuario edita y guarda:
   - Sin `id`: `POST configuration/profile` (create).
   - Con `id`: `PUT configuration/profile/:id` (update).
5. Al éxito → navega a `/configuration/profile` (no existe) o `/` según flujo.

**Flujos alternativos / edge cases**
- Diseño legacy con MUI `TextField` variant standard.
- `person_birthdate` se maneja como `moment` y se formatea a `YYYY-MM-DD`.
- La ruta de retorno post-create es incorrecta (`/configuration/profile` no existe en Router).

### Roles con acceso
- Cualquier usuario con `app.permissions["configuration/profile"]` — en la práctica todos pueden editar su propio perfil.

### Sub-funcionalidades / acciones
- Editar / crear perfil.
- Selector de fecha de nacimiento con `DatePicker` de MUI.

---

## Técnico

### Componentes
- `src/components/pages/UsersProfile/UserProfileForm.jsx`.
- MUI `TextField`, `@mui/x-date-pickers` `DatePicker`.
- `BoldSelect` (utilidad local para selects).

### Estado y contextos
- `AppContext` — `app.permissions`.
- Estado local: `data`, `formData`, `maritalStatusList`, `sexList`, `birthdate`.

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| GET   | `configuration/profile?action=getParamsUpdate` | On mount | Sex + maritalStatus. |
| GET   | `configuration/profile/:id` | Si hay `id` | — |
| POST  | `configuration/profile` | Al crear | — |
| PUT   | `configuration/profile/:id` | Al actualizar | — |

### Dependencias externas
- `moment-timezone`, MUI, `react-i18next`.

### Notas de implementación
- Pantalla candidata a deprecar en favor de [[My Profile]] + una versión editable moderna.
- Enlaces cruzados: [[My Profile]].
