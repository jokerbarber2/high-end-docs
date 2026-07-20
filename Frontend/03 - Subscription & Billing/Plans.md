# Plans

## Ruta

`/plans-subscription`

## Funcional

### Descripción
Landing pública que muestra el plan Profesional de Barberlytics con las opciones Annual/Monthly, sus features destacadas y CTAs para probar gratis o comprar. También sirve como pantalla de actualización de plan cuando un usuario existente proviene de una suscripción expirada.

### Flujos
1. Usuario aterriza en `/plans-subscription` (por URL directa, desde marketing, o desde el modal `SubscriptionExpired` disparado en [[OTP Verification]] con error `0276`).
2. Al montar, `GET /subscriptions` carga los planes disponibles.
3. Se selecciona por default `Annual` (subscription `Anual` con `duration: 12`). Al cambiar a `Monthly` selecciona `Grow` con `duration: 1`.
4. El precio se recalcula dinámicamente y se muestran las features en cards.
5. Botón "Try it for free" (solo si `isUpdatePlan === false`) → navega a `/buy-subscription` con `state: { subscription, planType: "Monthly", free: true }`.
6. Botón "Buy now":
   - Si `isUpdatePlan === false` → navega a `/buy-subscription` con `state: { subscription, planType }`.
   - Si `isUpdatePlan === true` → `POST /subscriptions/update/plan` con `{ username, subscription_uuid, subscription_total_paid }`; en éxito abre en nueva ventana el link de pago devuelto (`response.data.data.link`).

**Flujos alternativos / edge cases**
- Parámetros de query alternativos (usados por la app móvil): `?isUpdatePlan=true&phone=...` — se leen con `useSearchParams` y sirven como fallback si no hay `state`.
- Cambio de idioma ES/EN.
- Si `GET /subscriptions` falla, la pantalla queda sin planes visibles.

### Roles con acceso
- **Owner** (profile 1) — sí (upgrade de plan)
- **Admin** (profile 2) — sí (upgrade)
- **Manager** (profile 3) — n/a
- **Receptionist** (profile 4) — n/a
- **Barber** (profile 5) — n/a
- **Barber (self-employed)** (profile 6) — n/a
- Público sin cuenta — sí (comprar/probar)

### Sub-funcionalidades / acciones
- Cambiar Anual/Mensual (`TabsFilter`).
- Iniciar prueba gratuita.
- Comprar plan.
- Actualizar plan (flujo `isUpdatePlan`).
- Cambio de idioma.

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| GET   | `{urlBackend}/subscriptions` | On mount | Lista de planes con `subscription_name`, `subscription_duration`, `subscription_price`, `subscription_uuid`, `subscription_discount`. |
| POST  | `{urlBackend}/subscriptions/update/plan` | Botón "Buy now" en modo `isUpdatePlan` | Body: `{ username, subscription_uuid, subscription_total_paid }`. Respuesta contiene `data.link` que se abre en nueva pestaña. |

---

## Técnico

### Componentes
- `src/components/pages/Subscriptions/PlansSubscriptionsScreen.jsx` — pantalla completa.
- `src/components/Migrar/componentes/filter/TabsFilter` — selector Annual/Monthly.
- `src/components/atoms/Cards/Calendar/CardDetailsWithIconSimple` — cada card de feature.
- `ButtonPrimary`, `ButtonOutline`.

### Estado y contextos
- `useState`: `isUpdatePlan`, `phone`, `loader`, `language`, `data`, `dataFilter`, `planType`, `error`.
- `useLocation`, `useSearchParams` — para leer `state` (viene de OTP/otras pantallas) o los query params (viene de mobile app).
- `useTranslation`.

### Dependencias externas
- `axios`, `react-i18next`, MUI.

### Notas de implementación
- Selección de plan **hardcodea** los nombres (`"Anual"` / `"Grow"`). Si cambian en el backend, la UI queda vacía.
- `calcTotal()` en modo update usa `dataFilter?.subscription_price * dataFilter?.subscription_duration` y aplica `subscription_discount` como porcentaje.
- `handleNavigateFree` fuerza el plan `Grow`/`Monthly` con `free: true`.
- El pago se maneja fuera del dominio via `window.open(link, "_blank")` — ver [[Buy Subscription]].
- Enlaces cruzados: [[Buy Subscription]], [[Payment Approved]], [[Payment Declined]], [[OTP Verification]].
