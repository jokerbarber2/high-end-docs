# Buy Subscription

## Ruta

`/buy-subscription`

## Funcional

### Descripción
Formulario público de compra del plan seleccionado. Es el "paso 1 de 2" del onboarding de pago: recoge datos de la cuenta (mismos campos que Signup) más aceptación de políticas y calcula un resumen de pago. Según sea trial gratuito o pago, dispara distintos endpoints.

### Flujos
1. Usuario llega desde [[Plans]] con `state: { subscription, planType, free? }`.
2. Al montar: `GET /signup` (catálogos de países/timezones) y luego `GET /subscriptions/plan={uuid}` para cargar los detalles del plan seleccionado (`subscription_price`, `subscription_duration`, `subscription_discount`, etc.).
3. Usuario completa: `name`, `lastname`, `company_name`, `email`, `username` (teléfono), `howManyBarbers`, `country`, `timezone` y marca "acepto políticas".
4. Panel derecho muestra el resumen: precio del plan, stores adicionales (si `storesQuantity > 1`, cada uno suma `$100`), y total calculado por `calcTotal()`.
5. Botón "Continue":
   - Si `subscriptionFree === true` → `POST /subscriptions/payment/free` con el body y navega a `/download-app`.
   - Si es pago → `POST /subscriptions/payment/link` con el body y abre el link devuelto (`response.data.data.link`) en nueva pestaña — la pasarela redirige luego a `/payment-aproved` o `/payment-declined` con los query params de la transacción.

**Flujos alternativos / edge cases**
- Botón flecha atrás (`href="/"`) — hace navegación completa al home.
- Modal `PolicyAndTerms` (`PolicyAndTermsModal.jsx`) para leer políticas. Al aceptar setea `user_policy_acceptance = 1` en el form.
- Cambio de idioma ES/EN.
- Si falta aceptar políticas, se muestra mensaje debajo del checkbox.

### Roles con acceso
- Público sin cuenta — sí (flujo principal)
- **Owner** (profile 1) — sí (para renovar plan si viene desde el flujo)
- Otros roles — no aplican.

### Sub-funcionalidades / acciones
- Cargar catálogos país/timezone y detalle del plan.
- Modal de políticas.
- Cálculo dinámico de total (`calcTotal`) — plan × duración − descuento + stores adicionales.
- Enviar solicitud de pago (free vs paid).

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| GET   | `{urlBackend}/signup` | On mount | Trae `timezones` y `countries`. |
| GET   | `{urlBackend}/subscriptions/plan={uuid}` | On mount (tras `/signup`) | Detalle del plan. `uuid` viene del `state`. |
| GET   | `{urlBackend}/configuration/public-policies` | Al abrir `PolicyAndTermsModal` | Trae políticas (usa la de tipo distinto a "Terms and Conditions"). |
| POST  | `{urlBackend}/subscriptions/payment/free` | "Continue" con `free: true` | Body con datos del form + `subscription_uuid` + `subscription_total_paid` + `subscription_price`. En éxito → `/download-app`. |
| POST  | `{urlBackend}/subscriptions/payment/link` | "Continue" con pago | Mismo body. Respuesta trae `data.link` para abrir en nueva pestaña (checkout externo, probablemente Bold). |

---

## Técnico

### Componentes
- `src/components/Migrar/screens/Subscriptions/BuySubscriptionScreen.jsx` — pantalla completa.
- `src/components/Migrar/screens/Subscriptions/PolicyAndTermsModal.jsx` — modal de aceptación de políticas.
- `InputTextValidate`, `InputEmail`, `InputPhone`, `InputSelect`.
- `ButtonPrimary`.

### Estado y contextos
- `useState`: `openPolicies`, `data`, `totalStores`, `totalBill` (no se usa), `loader`, `error`, `timezones`, `countries`, `messageError` (no se usa), `signup` (obsoleto, no se lee).
- `useForm` + `useWatch` para reaccionar a cambios (`storesQuantity`, `form`).
- `useLocation` para leer `state.subscription.subscription_uuid` y `state.free`.
- `useTranslation`.

### Dependencias externas
- `axios`, `react-hook-form`, `react-i18next`, MUI, SweetAlert2 (dentro del modal de políticas).
- Pasarela de pago: apertura del `link` devuelto por backend en nueva pestaña (integración externa; posiblemente Bold u otra procesadora — el link viene generado desde el backend).

### Notas de implementación
- **Deuda técnica**: `priceAdditionalStore = 100` está hardcodeado en el componente.
- **Deuda técnica**: variables `totalBill`, `messageError`, `signup` declaradas y nunca usadas.
- La sección "Additional stores" y campo `storesQuantity` están en el JSX comentados con `TODO:Release 2`.
- El modal `PolicyAndTermsModal` sólo carga la política que **no** es "Terms and Conditions" (por lógica actual del backend). Muestra HTML embebido con `dangerouslySetInnerHTML`.
- Enlaces cruzados: [[Plans]], [[Payment Approved]], [[Payment Declined]], [[Download App]].
