# Payment Integration

## Ruta

`/payment-integration`

## Funcional

### Descripción
Configuración de la integración con **Stripe** para procesar pagos de la sucursal. Se ingresan la Public Key y la Secret Key (en modo test), y se puede probar la conexión con la cuenta Stripe del negocio antes de guardar.

### Flujos
1. Usuario entra a `/payment-integration`.
2. Si `app.locationId` está vacío → muestra "Please select location" y no carga nada.
3. Con sucursal: `GET settings/stripe` devuelve `stripe_public_key` y `stripe_secret_key` (si ya se configuró).
4. El usuario pega/edita las keys y hace click en "Test connection":
   - `POST settings/stripe/account` con las keys actuales del form (sin guardar aún).
   - Si `success`: muestra toast "settings.connectionSuccess".
5. Al guardar (submit) → `POST settings/stripe` con `stripe_public_key` + `stripe_secret_key`.
6. Los iconos `fa-circle-question` junto a cada input abren un `CentralModal` con instrucciones e imagen de dónde encontrar la key en el dashboard de Stripe (`https://dashboard.stripe.com/test/apikeys`).

**Flujos alternativos / edge cases**
- Sin sucursal seleccionada: la card derecha muestra `t("selectLocation")` en rojo.
- Solo se soporta **Stripe** en este release; no hay flow para Bold u otros gateways aquí (Bold vive en `Manage Payment Method`).

### Roles con acceso
- **Owner** (profile 1) — sí.
- **Admin** (profile 2) — sí.
- **Manager** (profile 3) — sí (según `SettingsScreen`).
- **Receptionist / Barbers** — no.

### Sub-funcionalidades / acciones
- Test connection (sin guardar).
- Save connection.
- Ver ayuda con imagen para encontrar cada key.

---

## Técnico

### Componentes
- `src/components/Migrar/screens/Settings/PaymentIntegration.jsx`.
- `InputTextValidate`, `CentralModal`, `ButtonOutline`, `ButtonPrimary`, `HeaderViewScreen`.
- Imágenes: `assets/img/publicKeyStripe.png`, `secretKeyStripe.png`, `stripe.png`.

### Estado y contextos
- `AppContext` — `app.locationId`.
- `useForm` con `getValues` para leer sin submit.
- Estado local: `optionsVisible`, `modalTitle`, `modalDescription`, `formData`.

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| GET   | `settings/stripe` | On mount con locationId | Devuelve `data[0]` con las keys. |
| POST  | `settings/stripe/account` | Al hacer "Test connection" | Valida contra API de Stripe. |
| POST  | `settings/stripe` | Al guardar | Persiste las keys. |

### Dependencias externas
- **Stripe** — solo credenciales; no se usa SDK de Stripe en el frontend, todo va por backend.
- `react-hook-form`, `react-i18next`.

### Notas de implementación
- Las keys se envían al backend en claro; el backend debe encriptarlas.
- Solo modo test (los enlaces apuntan a `dashboard.stripe.com/test/apikeys`).
- Enlaces cruzados: [[Settings Root]], [[Payment Gateways]], [[Credit Card]], [[Manage Payment Method]].
