# Settings Payroll

## Ruta

`/settings/payroll`

## Funcional

### Descripción
Configuración del ciclo de pago de nómina de la sucursal. Define si el pago es semanal (weekly), quincenal (biweekly) o mensual (monthly) y el día de inicio del ciclo.

### Flujos
1. Owner o Manager entra a `/settings/payroll`.
2. Se pide `GET settings/payroll/params` que devuelve las opciones de `cycle` (WEEKLY, BIWEEKLY, MONTHLY) y los `days` (para WEEKLY).
3. Después se pide `GET settings/payroll` con la config actual y se prellena el form.
4. Al seleccionar `WEEKLY` → aparece select de días (lunes-domingo).
5. Al seleccionar `BIWEEKLY` → aparece select de 1-15.
6. Al seleccionar `MONTHLY` → aparece select de 1-30.
7. Guardar → `POST settings/payroll`.

**Flujos alternativos / edge cases**
- Si `app.locationId === ''` no permite guardar y muestra alerta "selectLocation".
- Cambiar de ciclo resetea `payroll_payment_start` a "".

### Roles con acceso
- **Owner** (profile 1) — sí.
- **Admin** (profile 2) — sí.
- **Manager** (profile 3) — si tiene `app.permissions["settings/payroll"]?.includes("update")`.
- **Receptionist / Barbers** — no.

### Sub-funcionalidades / acciones
- Seleccionar ciclo.
- Seleccionar día de inicio (según ciclo).
- Guardar.

---

## Técnico

### Componentes
- `src/components/Migrar/screens/Settings/SettingsPayrollFormScreen.jsx`.
- `src/components/Migrar/componentes/Inputs/InputSelect/InputSelect`.
- `HeaderViewScreen`.

### Estado y contextos
- `AppContext` — `app.locationId`.
- `useForm` (react-hook-form).
- Estado local: `cycle`, `day`, `formData`.

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| GET   | `settings/payroll/params` | On mount | Devuelve `cycle` y `days`. |
| GET   | `settings/payroll` | Después de params | Config actual. |
| POST  | `settings/payroll` | Al guardar | — |

### Dependencias externas
- MUI `Divider`.
- `react-i18next`.

### Notas de implementación
- Los arrays `listBiweeklyDays` (1-15) y `listMonthlyDays` (1-30) son locales del componente; el backend no los envía.
- Enlaces cruzados: [[Settings Root]], relacionado con módulo `Payroll` (`/payroll`) del área `06 - POS & Payroll`.
