# Payment Gateways

## Descripción

Barberlytics Web se integra con varios gateways de pago para diferentes propósitos:

| Gateway | Propósito | Pantalla | Endpoint backend |
|---|---|---|---|
| **Stripe** | Procesar pagos de la sucursal (cobrar a los clientes finales de la barbería) | [[Payment Integration]] (`/payment-integration`) | `settings/stripe`, `settings/stripe/account` |
| **Bold** | Tokenizar tarjetas del owner para cobrar la suscripción de Barberlytics | [[Manage Payment Method]] (`/settings/manage-payment`) | `payment-methods`, `payment-methods/register/token/card` |
| **Terminal POS físico** | Cobrar en la barbería con lector físico (TPN + auth key) | [[Payment Devices]] (`/devices`) | `devices/pos` |

Los tres viven en el módulo Settings pero cumplen roles distintos:
- Stripe = la barbería cobra a sus clientes.
- Bold = Barberlytics cobra a la barbería.
- POS = terminal físico complementario.

## Stripe

### Frontend
- `src/components/Migrar/screens/Settings/PaymentIntegration.jsx`.
- Solo se recogen las **API keys** (`stripe_public_key`, `stripe_secret_key`) y se envían al backend.
- **No se usa el SDK de Stripe** (`@stripe/stripe-js`) en el frontend. Todo el procesamiento va por backend.
- Botón "Test connection" hace `POST settings/stripe/account` para validar credenciales.

### Endpoints
| Verbo | Ruta | Uso |
|-------|------|-----|
| GET   | `settings/stripe` | Traer keys actuales |
| POST  | `settings/stripe` | Guardar keys |
| POST  | `settings/stripe/account` | Test de conexión |

### Notas
- Solo modo test soportado hoy (los enlaces apuntan a `dashboard.stripe.com/test/apikeys`).
- Las keys se guardan por sucursal (`app.locationId`).

## Bold (gateway de suscripción)

### Frontend
- `src/components/Migrar/screens/Settings/ManagePaymentMothodScreen.jsx`.
- `src/components/atoms/RightModal/BodyBillingPayModal.jsx` — form que redirige al gateway externo.
- Utilidad: `src/utils/BoldSelect.jsx`, `src/utils/BoldLogin.jsx` (`Logout` — no confundir con el gateway).

### Flujo
1. Usuario click "Add payment method" → se abre modal con datos.
2. Al confirmar, se redirige al gateway Bold con los parámetros de la transacción.
3. Bold procesa y retorna al mismo `/settings/manage-payment` con query params:
   - `responseCode`, `transactionReferenceId`, `transactionNumber`, `batchNumber`, `cardType`, `cardLast4Digit`, `transactionId`, `responseApprovalCode`, `RRN`, `totalAmount`, `amount`, `responseCardToken`, `consumerId`.
4. El frontend lee los params, valida `responseCode === "200"` y hace `POST payment-methods/register/token/card` con todo el body.
5. Después limpia los query params con `handleResetParams`.

### Endpoints
| Verbo | Ruta | Uso |
|-------|------|-----|
| GET   | `payment-methods` | Listar tarjetas |
| POST  | `payment-methods/register/token/card` | Registrar token del gateway |
| PUT   | `/payment-methods/payment-default/:cardId` | Marcar default |
| DELETE| `payment-methods/:id` | Borrar |

### Notas
- Bold es un gateway colombiano; los nombres de campos (RRN, batchNumber, transactionReferenceId) son propios de su API.
- La URL exacta del redirect vive en `BodyBillingPayModal.jsx` (no analizado línea por línea aquí).

## Terminal POS físico

### Frontend
- `src/components/Migrar/screens/Settings/PaymentDevicesScreen.jsx`.

### Datos
Cada `devicepos` guarda `name`, `sn` (serial), `tpn` (Terminal Product Number), `authkey` y `location_id`.

### Endpoints
| Verbo | Ruta | Uso |
|-------|------|-----|
| GET   | `devices/pos` | Listar |
| POST  | `devices/pos` | Crear |
| PUT   | `devices/pos/:id` | Actualizar |
| DELETE| `devices/pos/:id` | Borrar |

### Notas
- El terminal físico probablemente se comunica con Barberlytics vía backend por webhook o polling — no hay integración directa desde el navegador.

## Enlaces cruzados
- [[Payment Integration]]
- [[Manage Payment Method]]
- [[Payment Devices]]
- [[Credit Card]]
- [[Billing Details]]
