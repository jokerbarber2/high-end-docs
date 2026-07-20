# Checkout Appointment

## Ruta

`/checkout-appointment` — pantalla de cobro de una cita (bill).

## Funcional

### Descripción
Pantalla de POS. Se navega hasta acá desde el [[Calendar]] (menú "checkout" del header o desde el detalle de una cita), desde un quick sale o desde un walk-in. Muestra los items del bill (servicios, productos, walk-ins combinados), permite editar cantidades y precios, agregar más servicios/productos, dividir el bill, combinar bills, y cobrar por CASH / STRIPE (payment link) / MIXED / GIFT_CARD.

### Flujos
1. Se llega con `location.state.data` (array de bills) o `location.state.quickSale` (id).
2. `id` se setea al `bill_id`.
3. `getPaymentMethods` → `GET /settings/pos-payment-methods` — filtra `CARD` y elimina `MIXED` si no hay `GIFT_CARD`/`STRIPE`.
4. `sendRequest` → `GET bills/:id` — trae el detalle completo del bill (`bills_details`, `bill_subtotal`, `bill_total`, etc.).
5. El usuario ve el resumen a la derecha, los métodos de pago a la izquierda.
6. Puede modificar cantidades (`increaseAndDecreaseQuantity`), precios (`updatePriceInBackend` → `PUT pos/update/pricing/:id`), eliminar items (`deleteMethod`), agregar productos/servicios/walk-ins, combinar bills (`BodyAppointmentCombine`) o dividir (`BodySplitPayment`).
7. Al seleccionar método de pago (`updateBill(type)`):
   - CASH → `CashPaymentModal`.
   - STRIPE → `handlePaymentLink` → `POST bills/payment/link/:id` → muestra link para compartir.
   - MIXED → `BodyPaymentMixedModal` (multiple methods combined).
   - Otro → `BodyCheckoutTipsModal` para agregar tips y confirmar.
8. Al confirmar pago → `BodyPaymentConfirmedModal` o `BodyPaymentPendingModal` según respuesta.
9. Redirección a `SendReceiptModal` para enviar recibo por email/SMS.

**Flujos alternativos / edge cases**
- Si `bill_status === 'PAID'`, muchos handlers cambian: no permite editar items, sólo permite ver o enviar recibo.
- Si no hay booking asociado (`bills_details.some(item => item.booking_id !== null)` es false), la lógica de payment link calcula el fee de credit card en frontend a partir de `settingfeecreditcard_type`/`rate`.
- `deleteMethod('bills/:id')` — elimina el bill completo si borra el único item.

### Roles con acceso
- Cualquier perfil con permission `pos.view` (heredado del menú). Botones internos limitados por:
  - `pos.create` — agregar productos.
  - `pos.update` — editar cantidad, combinar, split.
  - `pos.delete` — eliminar items.
  - `pos.price` — editar precio.
  - `booking.create` — agregar servicios o walkins.
  - `booking.update` — combinar bookings.

### Sub-funcionalidades / acciones
- Agregar productos (`BodyCheckoutQuickSaleModal`).
- Agregar servicios (`ModalCreateAppointment` en modo `addService`).
- Combinar appointments (`BodyAppointmentCombine`).
- Agregar walk-in (`BodyAddWalkingModal`).
- Split del bill (`BodySplitPayment`).
- Editar item (`BodyCheckoutEditAppointmentModal`).
- Editar precio inline (formato es-CO con puntos como miles y coma como decimal).
- Cambiar cantidad (recalcula subtotal/taxes en frontend).
- Cobrar con múltiples métodos.
- Enviar recibo.

---

## Técnico

### Componentes
- `src/components/Migrar/screens/Pos/CheckoutAppointment/CheckoutAppointment.jsx` (1220 líneas).
- Modales asociados (dentro de `src/components/Migrar/screens/Pos/`):
  - `CashPaymentModal/`
  - `CheckoutTips/BodyCheckoutTipsModal`
  - `BodyPaymentConfirmed/BodyPaymentConfirmedModal`
  - `BodyPaymentPending/BodyPaymentPendingModal`
  - `BodySplitPayment/BodySplitPayment`
  - `BodyAppointmentCombine/BodyAppointmentCombine`
  - `BodyAddWalking/BodyAddWalkingModal`
  - `SendReceiptModal/`
- `src/components/atoms/RightModal/BodyPaymentMixedModal.jsx`.
- `src/components/atoms/RightModal/BodyPaymentLinkModal.jsx`.
- `src/components/atoms/RightModal/CheckoutAppointment/BodyCheckoutQuickSaleModal.jsx`.
- `src/components/atoms/RightModal/CheckoutAppointment/BodyCheckoutEditAppointmentModal.jsx`.
- `src/components/Migrar/screens/Calendar/CreateAppointment/ModalCreateAppointment.jsx` — modal de agregar servicio.
- Cards: `CardWithIncrease`, `CardDetailsWithIcon`.

### Estado y contextos
- `AppContext` — `permissions`, `locationId`, `timezone`, `formatHour`.
- Estado local (~30 useState): `data`, `id`, `customerId`, `tips`, `tipsType`, `paymentMethods`, `paymentResponse`, `paymentMethod`, `billDetailPaid` (objeto con `tipOption`, `tipValue`, `tipTotal`, `totalPaid`, `feeOption`, `feeValue`, `feeTotal`, `billTotal`, `billTotalCalculate`, `cashTotal`, `paymentMethod`), y una decena de flags de modales.

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| GET | `bills/:id` | On mount + tras cada mutación | Detalle del bill. |
| GET | `/settings/pos-payment-methods` | On mount | Métodos disponibles. |
| POST | `bills/payment/link/:id` | Al pagar con STRIPE | Genera link Stripe. |
| DELETE | `bills/:billdetail_id` | Al borrar un item | Ojo: usa `endpoint + '/' + billDetailId` con `endpoint = 'bills'`. |
| DELETE | `bills/:id` | Al eliminar bill completo (`deleteMethod`). |
| PUT | `pos/:id` | Al iniciar cobro (`updateBill`) | Sync de cantidades. |
| PUT | `pos/update/pricing/:id` | Al editar precio inline | Actualiza `billdetail_id`. |

### Dependencias externas
- `moment-timezone`.
- `react-i18next`, `react-router-dom`.
- Stripe (indirecto vía backend con `payment/link`).

### Notas de implementación
- Componente muy grande (1220 líneas) — deuda técnica para dividirlo.
- El id del bill viene por `location.state`; si el usuario refresca la página, se pierde y el componente rompe porque `id` queda undefined.
- Cálculo de fee de credit card se hace en frontend en `handlePaymentLink` — duplica lógica que debería estar en backend.
- Formato de precio hardcodeado a `es-CO` (`Intl.NumberFormat('es-CO', ...)`) — no respeta el locale del usuario.
- Enlaces cruzados: [[Calendar]], [[Search Appointment]], [[Transactions]], [[Sales Tips]].
