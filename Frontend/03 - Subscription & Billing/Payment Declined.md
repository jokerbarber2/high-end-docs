# Payment Declined

## Ruta

`/payment-declined`

## Funcional

### Descripción
Callback público de la pasarela de pago cuando la transacción es rechazada. Recibe los parámetros de la transacción por query string, notifica al backend del fallo y muestra un resumen con la opción de volver al listado de planes o pedir ayuda.

### Flujos
1. La pasarela redirige al usuario a `/payment-declined?responseCode=...&transactionReferenceId=...&...`.
2. Si `responseCode` está presente, al montar dispara `handleSubmitForm()`.
3. Se hace `POST /subscriptions/failed/payment` con los 11 campos del body (`responseCode`, `transactionReferenceId`, `transactionNumber`, `batchNumber`, `cardType`, `cardLast4Digit`, `transactionId`, `responseApprovalCode`, `RRN`, `totalAmount`, `amount`).
4. Se limpian los query params (`replace: true`).
5. Se muestran los datos devueltos (`name`, `lastname`, `username`, `email`, `plan`, `price`).
6. Botón "Back to home" → `/plans-subscription` (para reintentar la compra).
7. Link "Need help?" → `/authenticate/contact`.

**Flujos alternativos / edge cases**
- Componente `Steps` muestra step 1 como error (icono X) y step 2 activo con "Declined".
- Cambio de idioma ES/EN.
- Si el request falla, no se muestra el detalle (los `data.length === 0`).

### Roles con acceso
- Público (viene desde la pasarela) — sí
- Usuarios existentes que reintentan pago — sí

### Sub-funcionalidades / acciones
- Reportar el pago fallido al backend.
- Volver a la selección de planes.
- Contactar soporte.
- Cambio de idioma.

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| POST  | `{urlBackend}/subscriptions/failed/payment` | On mount (si hay `responseCode`) | Body con 11 campos de la transacción. Respuesta: `data[0]` con `name`, `lastname`, `username`, `email`, `plan`, `price`. |

---

## Técnico

### Componentes
- `src/components/pages/Subscriptions/PaymentDeclinedScreen.jsx` — pantalla completa.
- `src/components/Migrar/componentes/steps/Steps` — indicador de pasos (con `errorStep={1}`).
- `ButtonOutline`.

### Estado y contextos
- `useState`: `data`, `loader`, `language`, `stepPosition`.
- `useSearchParams` para leer y limpiar los query params.
- `useTranslation`.

### Dependencias externas
- `axios`, `react-i18next`, MUI.
- Integración con pasarela de pago (misma que Approved).

### Notas de implementación
- El body del POST tiene 11 campos vs los 13 del Approved (no envía `responseCardToken` ni `consumerId`). Sin embargo el `handleResetParams` sí borra esos dos — asimétrico.
- Enlaces cruzados: [[Plans]], [[Buy Subscription]], [[Payment Approved]], [[Contact]].
