# Giftcard View

## Ruta

`/giftcards/view/:id`

## Funcional

### Descripción
Detalle de solo lectura de una giftcard. Muestra dos secciones: información de compra (leader, código, valor, teléfono, forma de pago, fechas) y información del beneficiario (nombre, email, valor usado, residuo, fecha de cambio). Incluye acción de envío (RightModal) para reenviar la giftcard al beneficiario.

### Flujos
1. On mount `GET giftcards/:id`.
2. Datos rellenados en `TextField` readOnly.
3. Botón "Actions" → dropdown → "Sent" abre `RightModal` con formulario (teléfono, email, nombre, apellido, mensaje). Botón Send está pendiente de wiring API (marcado como TODO RELEASE_2).

**Flujos alternativos / edge cases**
- Campos "Payment method" y "Expire" están hardcoded con "PENDIENTE API" / "Pendiente en la BD".
- Back button vuelve a la anterior.

### Roles con acceso
- No hay filtro explícito; el acceso depende del usuario que llegue a la ruta.

### Sub-funcionalidades / acciones
- Ver detalle.
- Abrir modal de envío (funcionalidad pendiente).

---

## Técnico

### Componentes
- `src/components/pages/Giftcards/GiftcardsView.jsx` — pantalla.
- `atoms/RightModal/RightModal` — modal lateral de envío.
- `atoms/Buttons/ButtonPrimary`, `ButtonOutline`.
- `Migrar/componentes/Inputs/InputPhone/InputPhone`, `InputEmail`.
- `@mui/material` `TextField`.

### Estado y contextos
- `useState`: `permissions`, `data`, `visible`, `formData`.
- `useContext(AppContext)`.
- `useFetch`, `HandlerApp` (`cardNumberMask`, `formatCurrency`, `getDate`).
- `react-hook-form` para el form del modal (no llega a enviarse).

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| GET | `giftcards/:id` | On mount | Detalle. |
| POST | `?` | Send (TODO) | Pendiente de definir según API. |

### Dependencias externas
- `@mui/material` `TextField`.

### Notas de implementación
- Hay campos placeholder ("Payment method", "Expire") con texto "PENDIENTE API" — el backend aún no los expone.
- El formulario del modal `giftcardFormBody` está estático, no conectado.
- Enlaces cruzados: [[Customer Giftcards]].
