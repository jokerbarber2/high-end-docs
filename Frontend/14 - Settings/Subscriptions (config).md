# Subscriptions (config)

## Ruta

- `/configuration/subscriptions` — listado.
- `/configuration/subscriptions/view/:id` — detalle.
- `/configuration/subscriptions/create` — crear plan.
- `/configuration/subscriptions/edit/:id` — editar plan.

## Funcional

### Descripción
CRUD del **catálogo de planes de suscripción** de la plataforma (rol super-admin). Aquí se administran los planes que después ven los owners al suscribirse. **No es la pantalla donde el owner compra su plan** — esa es [[Buy Subscription]] (`/buy-subscription`) y [[Plans Subscriptions]] (`/plans-subscription`).

### Flujos
1. Super-admin entra a `/configuration/subscriptions`.
2. `GET configuration/subscriptions` devuelve el catálogo.
3. Tabla con columnas: `id`, `subscription_name`, `subscription_type`, `subscription_price`, `subscription_duration`, `action`.
4. Acciones por fila: view, create, update, delete, activate/inactivate, refresh.

**Flujos alternativos / edge cases**
- Filtros de duration/type comentados/no implementados.

### Roles con acceso
- Solo super-admin o rol con `app.permissions["configuration/subscriptions"]`.
- **Los owners y barbers NO deben entrar acá**.

### Sub-funcionalidades / acciones
- CRUD estándar.
- Activate/Inactivate plan.

---

## Técnico

### Componentes
- `src/components/pages/Subscriptions/Subscriptions.jsx` — listado.
- `src/components/pages/Subscriptions/SubscriptionsView.jsx` — detalle.
- `src/components/pages/Subscriptions/SubscriptionsForms.jsx` — form create/edit.
- `react-data-table-component`.

### Estado y contextos
- `AppContext` — `app.permissions`, `app.menus`.
- Estado local: `data`, `permissions`, `menus`, `filters`.

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| GET   | `configuration/subscriptions` | On mount | — |
| PUT   | `configuration/subscriptions/:id` | Al cambiar status | `action: 'updateStatus'`. |
| DELETE| `configuration/subscriptions/:id` | Al borrar | — |

### Dependencias externas
- `react-data-table-component`, `react-i18next`.

### Notas de implementación
- No confundir con el flujo comercial de compra en `03 - Subscription & Billing`.
- Enlaces cruzados: [[Buy Subscription]], [[Plans Subscriptions]], [[Settings Root]].
