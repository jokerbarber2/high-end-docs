# Barber Users (permissions & services)

## Rutas

- `/team/usersbarber/view/:id` — vista simple de un barbero (perfil clásico).
- `/team/usersbarber/permissions/:id` — matriz de permisos por endpoint.
- `/team/usersbarber/services/:id` — asignación de servicios que atiende.

## Funcional

### Descripción
Conjunto de pantallas clásicas para un barbero (previas a la migración a `TeamViewTabs`). Aún se usan para: mostrar el perfil, configurar permisos por endpoint (matriz view/update/create/delete/inactive) y asignar servicios que puede realizar con su precio, duración y fee.

### Sub-pantallas
1. **View** (`BarbersView`) — perfil de solo lectura con nombre, nivel, tipo de pago, teléfono, áreas de interés, email, tipo de cliente y toggle de "Scheduling visibility".
2. **Permissions** (`BarbersPermissionsForms`) — matriz enorme con checkbox por endpoint (companies, calendar, booking, customer, customer/notes, customer/reputation, y más). El body respeta la clave del endpoint como propiedad del objeto formData.
3. **Services** (`TeamServicesScreen`) — lista de servicios del negocio con checkbox de activación, precio, precio para cliente nuevo, duración y fee.

### Flujos
- **View**: `GET team/usersbarber/:id` → rellena TextFields readonly.
- **Permissions**: `GET configuration/permissions/:id` (por deducción del endpoint declarado) → formData → checkboxes.
- **Services**: `GET services/services-barber/:id?action=getAllBarberForServices` → lista con checkboxes; permite guardar activos por barbero.

**Flujos alternativos / edge cases**
- Los "areas of interest" en `BarbersView` están hardcoded (Haircut, Beard, Color…) — TODO: conectar a datos reales.
- `BarbersView` no tiene submit; es solo lectura.
- Las acciones del dropdown "Actions" en el header están vacías (links `#`).

### Roles con acceso
- Requiere permisos configurados por endpoint específico.

### Sub-funcionalidades / acciones
- Ver perfil de barbero.
- Toggle "Select all" en services.
- Editar permisos por endpoint.

---

## Técnico

### Componentes
- `src/components/pages/Barbers (users)/BarbersView.jsx` — vista perfil.
- `src/components/pages/Team/BarbersPermissionsForms.jsx` — matriz de permisos.
- `src/components/pages/Barbers (users)/TeamServicesScreen.jsx` — asignación de servicios.
- `src/components/pages/Barbers (users)/NavbarBarbers.jsx`, `NavbarEditBarbers.jsx` — navegación entre las 3 sub-pantallas.
- `Migrar/screens/Services/ServicesLocations/CardSimpleWithImageServices` — card por servicio.
- `atoms/Inputs/SwitchObject`.
- `@mui/material` `TextField`, `Checkbox`, `FormControlLabel`.

### Estado y contextos
- `useState` local en cada pantalla.
- `useContext(AppContext)` — permissions.
- `useFetch`, `HandlerApp`.

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| GET | `team/usersbarber/:id` | View | Perfil. |
| GET | `configuration/permissions/:id` | Permissions | Matriz por endpoint. |
| GET | `services/services-barber/:id?action=getAllBarberForServices` | Services | Lista de servicios con estado por barbero. |
| POST/PUT | (según screen) | Submit | Guardar cambios. |

### Dependencias externas
- `react-hook-form` en `TeamServicesScreen`.
- `@mui/material`.

### Notas de implementación
- Estas pantallas son legadas (pre `TeamViewTabs`) — probablemente candidatas a migración/deprecación.
- La matriz de permisos declara literalmente todos los endpoints del sistema como claves; considerar generar dinámicamente desde backend.
- Enlaces cruzados: [[Barber View]], [[Users]].
