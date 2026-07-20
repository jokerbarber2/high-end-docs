# Barber Rent Form

## Rutas

- `/team/barbers/create/rent`
- `/team/barbers/edit/rent/:id`

## Funcional

### Descripción
Wizard multi-paso (mismo componente `TeamFormTabs` que [[Barber Commission Form]]) para crear/editar un barbero que trabaja por renta (profile 6). Los pagos se modelan como renta fija/mensual en vez de comisión por servicio, y ese es el principal cambio funcional respecto a commission.

### Sub-tabs
- **Con ubicación**:
  1. Profile
  2. Services
  3. Payments (renta)
  4. Schedule
  5. Permissions
  6. Options
- **Sin ubicación**:
  1. Profile
  2. Locations
  3. Payments
  4. Schedule
  5. Permissions
  6. Options

### Flujos
Idénticos a [[Barber Commission Form]]. Diferencia clave: el sub-form del paso 3 usa `BarberRentPaymentsFormScreen` en vez de `BarberCommissionCompensationForm`, y el sub-form de permisos usa `BarberRentPermissionFormScreen` (no `BarberCommissionPermissionFormScreen`).

**Flujos alternativos / edge cases**
- Detección del modo por `location.pathname.includes('rent')` para renombrar tab "Compensation" → "Payments".
- Soporta también dual profile (ver [[Barber Commission Form]]).

### Roles con acceso
- Requiere `app.permissions["team/barbers"].includes("create")` o `update`.

### Sub-funcionalidades / acciones
Ver [[Barber Commission Form]].

---

## Técnico

### Componentes
- `src/components/Migrar/screens/Team/TeamFormTabs.jsx` — mismo orquestador; case `profile === 6`.
- `Barbers/Forms/BarberRentPaymentsFormScreen.jsx` — configuración de renta.
- `Barbers/Forms/BarberRentPermissionFormScreen.jsx` — permisos.
- Resto de sub-forms compartidos con commission.

### Estado y contextos
Ver [[Barber Commission Form]].

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| POST | `app/team` | Submit create | `team_form`, `team_services_form`/`team_locations_form`, `team_payment_form`, `team_schedule_form`, `team_permissions_barber_form`, `team_option_form`. |
| PUT | `app/team/:id` | Submit update | Igual. |

### Dependencias externas
Ver [[Barber Commission Form]].

### Notas de implementación
- El profile 6 corresponde al modelo "self-employed" en muchas partes del código (por ejemplo en `CustomersViewTabs` para precargar el barbero del calendar context).
- Enlaces cruzados: [[Barber Commission Form]], [[Barber View]], [[Barbers List]].
