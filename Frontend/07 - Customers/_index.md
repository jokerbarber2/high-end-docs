# Customers

Índice del módulo de clientes de Barberlytics. Este módulo agrupa la gestión completa del ciclo de vida del cliente en la barbería: creación, edición, visualización, notas, reputación, notificaciones, importación masiva, familiares (known) y giftcards.

## Pantallas

- [[Customers List]] — Listado principal `/customers` con filtros por tipo de cliente (New, Retention, Repeat, VIP, Pre-churn, Churn, Recovered, Block) y acciones de import/export.
- [[Customer Form]] — Formulario de creación (`/customers/create`) y edición (`/customers/edit/:id`).
- [[Customer View (Tabs)]] — Detalle del cliente (`/customers/:id`) con pestañas: Overview, Profile, Appointments, Payment, Products.
- [[Customer Family (Known)]] — Alta de familiares/conocidos asociados al cliente (`/customers/:idParent/create/known`).
- [[Import Customers]] — Importación masiva vía Excel (`/customers/import`) con stepper de 3 pasos.
- [[Customer Giftcards]] — Giftcards compradas y regaladas del cliente (`/customers/view/:id/giftcards`).
- [[Giftcard View]] — Detalle de una giftcard puntual (`/giftcards/view/:id`).
- [[Customer Notifications]] — Preferencias de notificaciones del cliente por SMS/email (`/notificaciones/customer/...`).
- [[Customer Notes]] — CRUD de notas asociadas a clientes (`/customer/notes` + view/create/edit).
- [[Customer Reputation]] — CRUD de reputación / valoraciones (`/customer/reputation` + view/create/edit).

## Endpoints principales

| Recurso | Endpoint base |
|---------|---------------|
| Clientes | `customers` |
| Familiares | `customers/knowns` |
| Notas | `customer/notes` |
| Reputación | `customer/reputation` |
| Notificaciones | `customer/show/notification/:id`, `customers/add/notification` |
| Giftcards del cliente | `customers/:id/giftcards` |
| Giftcards | `giftcards/:id` |
| Import masivo | `customers/massive/upload-customers` |
| Export | `download-customers?filter={type}` |

## Permisos

Las claves usadas en `app.permissions` para este módulo son:
- `customers` — CRUD principal (view/create/update/delete/import/download/active/inactive).
- `customers/knowns` — familiares.
- `customers/notes` — notas del cliente.
- `customer/notes` — CRUD estándar de notas (módulo interno).
- `customer/reputation` — CRUD de reputación.
- `calendar` — para crear citas desde la vista del cliente.
