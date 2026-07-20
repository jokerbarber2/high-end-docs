# Business Closed Periods

## Ruta

`/business-closed`

## Funcional

### Descripción
Gestión de períodos en los que la sucursal está cerrada (vacaciones, feriados no cubiertos, cierres por remodelación, etc.). Estos rangos bloquean la creación de reservas en el calendario para esas fechas.

### Flujos
1. Usuario entra a `/business-closed` desde `SettingsScreen > Business Closed`.
2. `GET closed-periods` devuelve el listado.
3. Se muestran en `CardEditAndDelete` con `start_date - end_date`, descripción y sucursal.
4. Click "Add new" → `RightModal2` con `BodyClosedPeriodsModal` (form para dates + descripción + location).
5. Guardar → callback `reloadData` que reejecuta `sendRequest`.
6. Editar → mismo modal con `id` de item seleccionado.
7. Borrar → `CentralModal` de confirmación → `DELETE closed-periods/:id`.

**Flujos alternativos / edge cases**
- Sin períodos: muestra `EmptyState` con imagen `closedPeriods`.
- El estado `showResult` evita mostrar el empty state antes de recibir la respuesta.

### Roles con acceso
- **Owner** (profile 1) — sí.
- **Admin** (profile 2) — sí.
- **Manager** (profile 3) — si tiene `app.permissions["closed-periods"]?.includes("view")`.
- **Receptionist / Barbers** — no en el menú.

### Sub-funcionalidades / acciones
- Add, edit, delete períodos.

---

## Técnico

### Componentes
- `src/components/pages/BusinessClosedPeriods/BusinessClosedPeriodsScreen.jsx`.
- `src/components/atoms/RightModal/BodyClosedPeriods/BodyClosedPeriodsModal.jsx`.
- `src/components/atoms/Cards/CardEditAndDelete.jsx`.
- `CentralModal`, `RightModal2`.

### Estado y contextos
- Estado local: `data`, `selectedItem`, `openModalEdit`, `openModalDelete`, `showResult`.
- `HandlerApp.formatDateShort` para mostrar fechas.

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| GET   | `closed-periods` | On mount | — |
| DELETE| `closed-periods/:id` | Al confirmar borrar | — |
| (POST/PUT dentro de `BodyClosedPeriodsModal`) | — | Al guardar | — |

### Dependencias externas
- `react-i18next`, `react-router-dom`.

### Notas de implementación
- El card tiene `navigate="customers"` como prop pero no se usa realmente (el card no navega on click).
- Enlaces cruzados: [[Settings Root]], `Calendar & Appointments`.
