# 03 - Subscription & Billing

Flujo público de suscripción y billing: selección de plan, formulario de compra, callbacks de la pasarela (aprobado/declinado), pantalla de descarga de app y visor público de facturas del POS.

## Índice

| Feature | Ruta | Archivo |
|---------|------|---------|
| Plans | `/plans-subscription` | [[Plans]] |
| Buy Subscription | `/buy-subscription` | [[Buy Subscription]] |
| Payment Approved | `/payment-aproved` | [[Payment Approved]] |
| Payment Declined | `/payment-declined` | [[Payment Declined]] |
| Download App | `/download-app` | [[Download App]] |
| Transaction Bill | `/transaction-bill/:id` | [[Transaction Bill]] |

## Billing en Settings (cubierto en 14 - Settings)

| Feature | Ruta | Cubierto en |
|---------|------|-------------|
| Billing Details & Invoices | `/settings/billing-details` | 14 - Settings |
| Manage Payment Method | `/settings/manage-payment` | 14 - Settings |

## Notas transversales

- **Flujo completo de compra**: `Plans → Buy Subscription → (pasarela externa) → Payment Approved | Payment Declined → Download App`.
- La pasarela de pago se abre en **nueva pestaña** (`window.open(link, "_blank")`) — el link es generado por `POST /subscriptions/payment/link` o `POST /subscriptions/update/plan`.
- Los callbacks `Payment Approved` y `Payment Declined` reciben ~13 y ~11 query params respectivamente y los reportan al backend con `POST /subscriptions/approved/payment` y `POST /subscriptions/failed/payment`.
- Los nombres de los parámetros (`responseCode`, `transactionReferenceId`, `RRN`, `responseCardToken`, etc.) sugieren integración con **Bold** como procesadora.
- El flujo de trial gratuito se dispara con `state.free = true` desde Plans y usa `POST /subscriptions/payment/free`.
- El endpoint `GET /subscriptions` lista planes; `GET /subscriptions/plan={uuid}` trae detalle de uno.
- Modal `SubscriptionExpired` (en `src/components/Migrar/screens/Subscriptions/SubscriptionExpired.jsx`) se dispara desde OTP (error `0276`) y desde otras pantallas cuando la suscripción vence.
- `Transaction Bill` es una feature **independiente** del flujo de suscripción — muestra facturas del POS al cliente final.
