# Manage Payment Method

## Ruta

`/settings/manage-payment`

## Funcional

### Descripción
Gestión de las tarjetas guardadas para pagar la suscripción de Barberlytics. Permite agregar tarjeta nueva (redirige al gateway externo Bold), marcar una como default, y eliminar. También procesa el retorno del gateway cuando el usuario vuelve con parámetros de query.

### Flujos
1. Owner entra a `/settings/manage-payment`.
2. Si la URL tiene `?responseCode=200` (retorno del gateway después de agregar tarjeta), se ejecuta `handleRegisterCardToken()` que hace `POST payment-methods/register/token/card` con todos los parámetros de la transacción (`transactionReferenceId`, `transactionNumber`, `cardLast4Digit`, `responseCardToken`, etc.).
3. Si el `responseCode` es distinto de 200, muestra error `subscriptionComponent.declinedStep`.
4. Si no hay `responseCode`, hace `GET payment-methods` para listar tarjetas.
5. Cada tarjeta se muestra en `CardPaymentMethod` con botones "Set default", "Delete" y el badge de default.
6. Botón "Add payment method" abre `RightModal2` con `BodyBillingPayModal` que redirige al gateway externo.

**Flujos alternativos / edge cases**
- Sin tarjetas: muestra `billing.noPaymentMethods`.
- Al setear default: `PUT /payment-methods/payment-default/:cardId`.
- Al borrar: `DELETE payment-methods/:id`.
- El `handleResetParams` limpia todos los query params del gateway después de procesarlos.

### Roles con acceso
- **Owner** (profile 1) — sí.
- **Admin / Manager** — según permisos.
- **Barbers** — no.

### Sub-funcionalidades / acciones
- Add card (redirige a Bold gateway externo).
- Set default.
- Delete card.

---

## Técnico

### Componentes
- `src/components/Migrar/screens/Settings/ManagePaymentMothodScreen.jsx` (typo en el nombre "Mothod").
- `src/components/atoms/RightModal/BodyBillingPayModal.jsx` — form que dispara la redirección al gateway.
- `src/components/atoms/Cards/CardMethodPay/CardPaymentMethod.jsx`.

### Estado y contextos
- `useSearchParams` de `react-router-dom` para leer los query params de retorno del gateway.
- Estado local: `data`, `isModalVisible`.

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| GET   | `payment-methods` | On mount (sin responseCode) | — |
| POST  | `payment-methods/register/token/card` | Al retornar del gateway con `responseCode=200` | Envía todos los params de la transacción. |
| PUT   | `/payment-methods/payment-default/:cardId` | Al marcar default | — |
| DELETE| `payment-methods/:id` | Al borrar | — |

### Dependencias externas
- **Bold** — gateway externo (aparentemente colombiano). Ver [[Payment Gateways]].
- `react-router-dom` `useSearchParams`.

### Notas de implementación
- El listado usa `data[0]` como tarjeta default en `Billing Details`, pero acá cada tarjeta tiene `paymentmethod_default` que decide el badge.
- Enlaces cruzados: [[Billing Details]], [[Payment Gateways]], [[Payment Integration]].
