# Payment Approved

## Ruta

`/payment-aproved`

## Funcional

### Descripción
Callback público de la pasarela de pago cuando la transacción es aprobada. Recibe los parámetros de la transacción por query string, los reporta al backend para confirmar la factura y muestra un recibo básico al usuario.

### Flujos
1. La pasarela redirige al usuario a `/payment-aproved?responseCode=...&transactionReferenceId=...&...` (13 query params).
2. Si `responseCode` está presente, al montar dispara `handleSubmitForm()`.
3. Se hace `POST /subscriptions/approved/payment` con el body armado desde los query params (`responseCode`, `transactionReferenceId`, `transactionNumber`, `batchNumber`, `cardType`, `cardLast4Digit`, `transactionId`, `responseApprovalCode`, `RRN`, `totalAmount`, `amount`, `responseCardToken`, `consumerId`).
4. Se limpian los query params de la URL (`setSearchParams(..., {replace: true})`).
5. En éxito se rellenan datos: nombre/apellido/teléfono/email de la suscripción, fecha de facturación, `transactionReferenceId`, plan, total.
6. Botón "Continue" → `/download-app`.

**Flujos alternativos / edge cases**
- Si el usuario recarga la pantalla sin query params, no dispara nada — pero tampoco muestra datos (los queda vacíos).
- Cambio de idioma ES/EN.
- El componente `Steps` muestra step 2 activo (Payment Confirmed) y step 3 pendiente (Download App).

### Roles con acceso
- Público (viene desde la pasarela) — sí
- Usuarios existentes que actualizan plan — sí

### Sub-funcionalidades / acciones
- Confirmar el pago al backend.
- Mostrar recibo (datos de la compra y del comprador).
- Navegar a Download App.
- Cambio de idioma.

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| POST  | `{urlBackend}/subscriptions/approved/payment` | On mount (si hay `responseCode`) | Body con 13 campos de la transacción. Respuesta: `data[0]` con `transactions[0].tx_subscription`, `bill_payment_date`, `bill_concept`, `bill_total_paid`. |

---

## Técnico

### Componentes
- `src/components/pages/Subscriptions/PaymentAprovedScreen.jsx` — pantalla completa.
- `src/components/Migrar/componentes/steps/Steps` — indicador de pasos.
- `ButtonPrimary`.

### Estado y contextos
- `useState`: `loader`, `language`, `data`, `stepPosition`.
- `useSearchParams` para leer y limpiar los query params.
- `useTranslation`.

### Dependencias externas
- `axios`, `react-i18next`, MUI.
- Integración con la pasarela de pago (probablemente Bold): los nombres de los query params sugieren esa procesadora.

### Notas de implementación
- La URL contiene `aproved` (typo, falta la `p`). Es la ruta oficial usada por el backend en el callback.
- `getFormatDate` limpia `+00:00`/`+00` del string antes de `new Date(...)` para evitar shifts de zona.
- `formatCurrency` fija `USD` con `Intl.NumberFormat("en-US")` — no respeta la moneda de la compañía.
- Enlaces cruzados: [[Buy Subscription]], [[Download App]], [[Payment Declined]].
