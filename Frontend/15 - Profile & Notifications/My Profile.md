# My Profile

## Ruta

`/profile`

## Funcional

### Descripción
Pantalla "Mi perfil" para el usuario logueado. Agrupa en cards: información de la cuenta (nombre, teléfono, email, idioma, timezone), plan actual con precio y fecha de renovación, métodos de pago guardados y últimas 5 facturas descargables. Incluye un modal embebido con la pantalla de planes para cambiar suscripción.

### Flujos
1. Usuario entra a `/profile`.
2. Se ejecutan en paralelo:
   - `GET settings/billing-details` — plan, cards, transactions.
   - `GET /data-login/<username_encoded>` — email extra del usuario.
3. Se renderizan 4 cards:
   - **Cuenta** — avatar (o icono), nombre, phone, email, idioma (`ES`/`EN`), timezone.
   - **Plan** — nombre, precio, fecha de próxima renovación. Botón "Change" abre modal con `PlansSubscriptionsScreen`.
   - **Métodos de pago** — lista con icono por brand (`fa-brands fa-cc-visa`, `mastercard`, `amex`, `discover`). Botón "Manage" navega a `/settings/manage-payment`.
   - **Facturas** — últimas 5, con fecha, monto (dividido entre 100) y botón de descarga PDF. Si son > 5, botón "See all" navega a `/settings/billing-details`.
4. Descargar factura: `axios GET /settings/billing-details/download/:reference` con headers manuales (`Authorization`, `Profile`, `Company`, `Location`). Genera blob y dispara `<a download>`.

**Flujos alternativos / edge cases**
- Si no hay plan: muestra empty state con CTA "Subscribe".
- Si no hay tarjetas: mensaje empty.
- El modal de planes usa el `PlansSubscriptionsScreen` completo embebido (misma pantalla que en el flujo comercial).
- Las transacciones se filtran por `bill_delete === 0` y ordenan desc por `bill_created_at`.

### Roles con acceso
- Cualquier usuario autenticado. Los owners y admins verán más info (plan, facturas); los barberos verán su plan solo si el backend lo devuelve.

### Sub-funcionalidades / acciones
- Descargar factura.
- Ver todas las facturas.
- Cambiar plan (abre modal).
- Ir a Manage Payment Method.

---

## Técnico

### Componentes
- `src/components/pages/MyProfile/MyProfile.jsx` — pantalla.
- `src/components/pages/Subscriptions/PlansSubscriptionsScreen.jsx` — embebido en modal.
- `src/components/atoms/CentralModal/CentralModal.jsx`.

### Estado y contextos
- `AppContext` — `app.userFullname`, `app.userPhoto`, `app.language`, `app.timezone`, `app.token`, `app.profile`, `app.company`, `app.locationId`.
- Estado local: `billing`, `loading`, `accountExtra`, `plansModalOpen`.

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| GET   | `settings/billing-details` | On mount y al cambiar `locationId` | Devuelve plan, cards, transactions. |
| GET   | `/data-login/<username_encoded>` | On mount | Email y datos extra. `username` viene de localStorage y se pasa por `handlerApp.encode`. |
| GET   | `/settings/billing-details/download/:reference` | Al descargar factura | Blob PDF con headers manuales. |

### Dependencias externas
- `axios` directo (para blob).
- `moment-timezone` para formateo de fechas.
- `react-i18next`, `react-router-dom`.

### Notas de implementación
- `@author Carlos Mendez` en el JSDoc.
- Se ejecuta el fetch dependiente de `app.locationId`, pero la pantalla es global del usuario (no de sucursal); esto puede refrescar innecesariamente.
- Enlaces cruzados: [[Billing Details]], [[Manage Payment Method]], [[Buy Subscription]], [[Profile Configuration]].
