# SMS & OTP

## Descripción

El flujo de autenticación de Barberlytics Web se basa en OTP (One-Time Password) enviado por SMS. **El SMS se envía desde el backend propio**, no desde Firebase Auth ni Twilio directo desde el frontend. El frontend solo:
1. Pide al backend enviar el OTP.
2. Recibe el código del usuario.
3. Verifica el código contra el backend.
4. Guarda token y datos de sesión.

Firebase Auth **no** interviene en este flujo (aunque `FirebaseUtil.jsx` tiene helpers `signInAnonymously` sin uso activo).

## Flujo completo

### 1. Login inicial
`src/components/pages/Login.jsx`

1. Usuario ingresa `fuser` (número de teléfono) en `InputPhone`.
2. Submit → `axios POST env.urlBackend + '/login'` con `{ fuser }`.
3. Si `response.data.success`:
   - Guarda `phone` en `localStorage`.
   - Navega a `/authenticate/verifyotp`.
4. Errores conocidos:
   - `error.response.data.message === "0005"` → navega a `/authenticate/blocked`.
   - Cualquier otro → muestra alerta con `t(error.response.data.message)`.

### 2. Verificación de OTP
`src/components/pages/VerifyOTP.jsx`

1. Usuario ingresa el código de 6 dígitos en `fotp`.
2. Submit → `axios POST env.urlBackend + '/verifylogin'` con `{ fuser: <phone>, fotp: <code> }`.
3. Si tiene múltiples `companies`, abre modal `CentralModal` para elegir. Luego reenvía con `company_id`.
4. Si el login es exitoso, `responseData` incluye:
   - `token`, `user`, `username`, `userPhoto`, `numberInformation`, `profiles`, `profile`, `locations`, `company`.
   - `currency`, `country`, `formatHour`, `timezone`, `weekStart`, `customerNotifications`, `startHour`, `endHour`, `timeSlot`.
   - `showUploadClients`, `action` (por ejemplo `"ACCEPT_POLICIES"`).
5. Guarda todo en `localStorage` + cookies `bl_*` con dominio `.barberlytics.com` (para el kiosk cross-subdomain).
6. Si `action === "ACCEPT_POLICIES"`, muestra TyC + Privacy en línea y llama `POST /configuration/policy-acceptance` al confirmar.
7. Si no hay policies pendientes, navega según `profile`:
   - `<= 3` → `/`.
   - `> 3` con `showUploadClients` → `/authenticate/import-customer`.
   - Otros → `/calendar`.

### 3. Reenviar código
En `VerifyOTP.jsx`, botón "Resend code" hace de nuevo `POST /login` con el `fuser` guardado.

### 4. Cambio de número
`src/components/pages/ChangeNumberScreen.jsx` (ruta `/change-number/:id`) — flujo similar para cambiar el phone de un usuario existente.

### 5. Forgot number
`src/components/pages/ForgotNumber.jsx` (ruta `/authenticate/forgot-number`) — permite al usuario contactar soporte para recuperar acceso.

## Endpoints backend

| Verbo | Ruta | Payload | Respuesta |
|-------|------|---------|-----------|
| POST  | `/login` | `{ fuser }` | Éxito → se envió OTP. |
| POST  | `/verifylogin` | `{ fuser, fotp, company_id? }` | Token + sesión. |
| POST  | `/configuration/policy-acceptance` | `{ user, user_tyc_acceptance, user_policy_acceptance }` | Confirma aceptación. |

## Rol de Firebase

- **No es** Firebase Auth quien envía el SMS. Es el backend propio (probablemente usando Twilio o algún proveedor por detrás).
- Firebase se usa en paralelo únicamente para push notifications (FCM) — ver [[Firebase]].
- Si el backend cambia de proveedor de SMS, el frontend **no** requiere cambios.

## Almacenamiento local post-login

**localStorage**:
- `token`, `user`, `username`, `userPhoto`, `numberInformation` (double-base64), `profiles`, `profile`, `company`, `locations`, `locationId`, `showUpload`, `currency`, `country`, `formatHour`, `defaultFormatHour`, `timezone`, `weekStart`, `customerNotifications`, `startHour`, `endHour`, `timeSlot`.

**Cookies** (dominio `.barberlytics.com` si aplica):
- `bl_token`, `bl_user`, `bl_userPhoto`, `bl_company`, `bl_profile`, `bl_profiles`, `bl_locations`, `bl_timezone`, `bl_formatHour`, `bl_username`.

## Notas de implementación

- El teléfono se guarda con formato del `InputPhone` (por ver si es E.164 o local).
- El OTP tiene `minLength: 6, maxLength: 6` en el input.
- El error `0276` abre `SubscriptionExpired` en un `CentralModal` con CTA para actualizar plan.
- El helper `Logout()` de `src/utils/BoldLogin.jsx` se encarga del logout limpiando `localStorage` y cookies.

## Enlaces cruzados
- [[Firebase]] — messaging (no auth).
- [[In-app Notifications]] — usa el token FCM asociado en el login.
- [[Terms and Conditions]], [[Privacy Policies]] — se muestran en `VerifyOTP` cuando `action === "ACCEPT_POLICIES"`.
