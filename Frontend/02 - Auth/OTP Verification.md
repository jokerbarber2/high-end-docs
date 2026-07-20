# OTP Verification

## Ruta

`/authenticate/verifyotp`

## Funcional

### Descripción
Segundo paso del login: el usuario ingresa el código OTP de 6 dígitos que llegó a su teléfono. Aquí se completa el login, se guardan token/usuario/ubicaciones/configuración en `localStorage` y cookies compartidas, y — según el estado del usuario — se muestran políticas o se selecciona compañía.

### Flujos
1. Usuario llega desde Login (o desde `/change-number/:id` con `state.sendCode` para mostrar un banner "código reenviado").
2. Se lee `phone` de `localStorage` y se muestra la pantalla "Confirm your number".
3. Usuario ingresa el código de 6 dígitos (`fotp`) y presiona "Confirm".
4. Se hace `POST /verifylogin` con `{ fuser, fotp }`.
5. Si `companies.length > 0`, se abre un modal para elegir la compañía y luego se reenvía el request con `company_id`.
6. En caso exitoso, se guardan en `localStorage`: `token`, `user`, `username`, `userPhoto`, `numberInformation` (doble base64), `profile`, `profiles`, `locationId`, `locations`, `company`, `showUpload`, `currency`, `country`, `formatHour`, `defaultFormatHour`, `timezone`, `weekStart`, `customerNotifications`, `startHour`, `endHour`, `timeSlot`. Y en cookies (`bl_*`) para compartir con el kiosk cross-subdomain.
7. Si `action === "ACCEPT_POLICIES"`, se muestran los términos y luego la política de privacidad; al aceptar se hace `POST /configuration/policy-acceptance` y se navega según perfil.
8. Redirección final:
   - `profile <= 3` → `/`
   - `profile 5|6` con `showUpload === true` → `/authenticate/import-customer`
   - Resto de casos → `/calendar`

**Flujos alternativos / edge cases**
- "Resend code" reenvía usando `POST /login` con el mismo teléfono.
- Error `0276` → abre modal `SubscriptionExpired`; el footer del modal navega a `/plans-subscription` con `state: { isUpdatePlan: true, phone }`.
- Botón "back" regresa a `/authenticate`.
- Si el usuario ya tiene `user` y `token` al montar, redirige directamente (`/calendar` para perfiles 5/6, `/` para el resto).

### Roles con acceso
- **Owner** (profile 1) — sí
- **Admin** (profile 2) — sí
- **Manager** (profile 3) — sí
- **Receptionist** (profile 4) — sí
- **Barber** (profile 5) — sí
- **Barber (self-employed)** (profile 6) — sí

### Sub-funcionalidades / acciones
- Confirmar OTP (`POST /verifylogin`).
- Reenviar OTP (`POST /login`).
- Selección de compañía (modal con `SimpleCardSelectable`).
- Aceptación de políticas y términos (`POST /configuration/policy-acceptance`).
- Modal `SubscriptionExpired` para redirigir a compra de plan.

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| POST  | `{urlBackend}/verifylogin` | Confirmar OTP | Body: `{ fuser, fotp, company_id? }`. |
| POST  | `{urlBackend}/login` | Reenviar código | Body: `{ fuser }`. |
| POST  | `{urlBackend}/configuration/policy-acceptance` | Aceptar TyC + Privacidad | Body: `{ user, user_tyc_acceptance:1, user_policy_acceptance:1 }`. `user` viene del `numberInformation` decodificado (`atob(atob(...))`). |

---

## Técnico

### Componentes
- `src/components/pages/VerifyOTP.jsx` — pantalla y toda la lógica.
- `src/components/Migrar/componentes/Inputs/InputText/InputTextValidate` — input del código.
- `src/components/atoms/CentralModal/CentralModal` — modales de selección de compañía y suscripción vencida.
- `src/components/Migrar/screens/Subscriptions/SubscriptionExpired` — contenido del modal cuando error `0276`.
- `src/components/Migrar/componentes/simpleCardSelectable/SimpleCardSelectable` — cada card en el modal de compañías.

### Estado y contextos
- `useState`: `TyC`, `phone`, `error`, `loader`, `privacy`, `language`, `showPoliciesTerms`, `showPoliciesPrivacy`, `company`, `otp`, `companies`, `modalCompanies`, `modalDeleteService`.
- `useLocation`: para leer `sendCode` (bandera de código reenviado desde ChangeNumber).
- `useForm` para validar el OTP (`required`, `minLength: 6`, `maxLength: 6`).
- `Logout` de `src/utils/BoldLogin` — usado si falla la aceptación de políticas.

### Dependencias externas
- `axios`, `react-hook-form`, `react-i18next`, MUI.
- Cookies compartidas cross-subdomain (`.barberlytics.com`) para el kiosk.
- Doble `btoa`/`atob` sobre `numberInformation` (no es cifrado real, sólo ofuscación).

### Notas de implementación
- **Deuda técnica**: al parsear locations con `profile <=3`, si `locations.length === 1` toma `locations[0].location_id`, pero si es 0 falla (`locations[0]` es `undefined`). Considerar guard.
- **Deuda técnica**: `error.response.data.message` en el `.catch` puede tronar si no hay `response` (network error). No hay guard.
- `localStorage.setItem('locations', JSON.stringify(responseData.locations))` — si `locations` viene `null` se guarda literal.
- Se disparan dos botones de ayuda flotantes (uno en el `footer-branch` y otro suelto) — parece bug visual.
- Enlaces cruzados: [[Login]], [[Change Number]], [[Import Customer Onboarding]], [[Plans]], [[Buy Subscription]].
