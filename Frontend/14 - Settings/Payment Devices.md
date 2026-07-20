# Payment Devices

## Ruta

`/devices`

## Funcional

### Descripción
Registro y gestión de dispositivos físicos de POS (terminales de tarjeta) asociados a una sucursal. Se usa cuando la sucursal opera con un terminal físico que se comunica con Barberlytics vía TPN + auth key.

### Flujos
1. Usuario entra a `/devices` (aparece en `SettingsScreen` solo si `app.locationId !== ""`).
2. `GET devices/pos` devuelve los devices de la sucursal.
3. Se listan en `CardEditAndDelete` con nombre + serial + sucursal.
4. Click "Add new" o botón de card "Edit" → `RightModal2` con formulario:
   - `devicepos_name` (nombre visible).
   - `devicepos_sn` (serial number).
   - `devicepos_tpn` (Terminal Product Number, input numérico).
   - `devicepos_authkey` (auth key del terminal).
5. Guardar → `POST devices/pos` (create) o `PUT devices/pos/:id` (update). Se inyecta `location_id: app.locationId`.
6. Borrar → `CentralModal` → `DELETE devices/pos/:id`.

**Flujos alternativos / edge cases**
- Sin devices: `EmptyState` con imagen `device` y CTA.
- El modal usa `useEffect` para prellenar campos cuando `selectedItem` cambia.
- El mensaje de éxito al borrar dice `closedPeriods.delete` (copy/paste bug de i18n key).

### Roles con acceso
- **Owner / Admin / Manager** — si tienen locación seleccionada.
- **Barbers** — no.

### Sub-funcionalidades / acciones
- Add / Edit / Delete device.

---

## Técnico

### Componentes
- `src/components/Migrar/screens/Settings/PaymentDevicesScreen.jsx`.
- `src/components/Migrar/componentes/Inputs/InputNumber/InputNumber`.
- `RightModal2`, `CentralModal`, `CardEditAndDelete`, `EmptyState`.

### Estado y contextos
- `AppContext` — `app.locationId` (dispara el `sendRequest`).
- `useForm` (react-hook-form).
- Estado local: `data`, `selectedItem`, `openModalEdit`, `openModalDelete`, `showResult`.

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| GET   | `devices/pos` | On mount y al cambiar `locationId` | — |
| POST  | `devices/pos` | Create | Inyecta `location_id`. |
| PUT   | `devices/pos/:id` | Update | Inyecta `location_id`. |
| DELETE| `devices/pos/:id` | Delete | — |

### Dependencias externas
- `react-hook-form`, `react-i18next`.

### Notas de implementación
- La clave i18n del mensaje de delete está mal (`closedPeriods.delete` en vez de una propia del módulo devices).
- Enlaces cruzados: [[Settings Root]], [[Payment Integration]], [[Payment Gateways]].
