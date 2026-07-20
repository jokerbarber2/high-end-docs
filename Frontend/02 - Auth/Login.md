# Login

## Ruta

`/authenticate`

## Funcional

### Descripción
Pantalla de entrada a Barberlytics Web. El usuario ingresa su número de teléfono para recibir un código OTP y autenticarse. Es la puerta principal de la plataforma para todos los perfiles y también contiene los accesos a "olvidaste tu número", crear cuenta y contacto de soporte.

### Flujos
1. El usuario aterriza en `/authenticate`. Si ya existe `token` en `localStorage` se redirige automáticamente a `/`.
2. Selecciona idioma (ES/EN) desde el dropdown superior derecho — se persiste en `localStorage.language`.
3. Ingresa el teléfono en `InputPhone` (código de país + número).
4. Presiona el botón "Login" — se hace `POST /login` con el campo `fuser`.
5. Si la respuesta trae `success: true`, se guarda `phone` en `localStorage` y navega a `/authenticate/verifyotp`.
6. Si falla, se muestra un `Alert` con el mensaje traducido del código de error.

**Flujos alternativos / edge cases**
- Error `0005` en la respuesta: redirige a `/authenticate/blocked` (usuario bloqueado).
- `ERR_NETWORK`: se muestra "Network Error" sin traducir.
- Error 500: muestra el mensaje raw del backend.
- Botón "Forgot Number?" → `/authenticate/forgot-number`.
- Botón "Start Now" → `/authenticate/signup`.
- Enlace "Privacy Policy and Terms" → `/terms/terms-and-conditions`.
- Botón flotante de ayuda (esquina inferior derecha) → `/authenticate/contact`.

### Roles con acceso
- **Owner** (profile 1) — sí
- **Admin** (profile 2) — sí
- **Manager** (profile 3) — sí
- **Receptionist** (profile 4) — sí
- **Barber** (profile 5) — sí
- **Barber (self-employed)** (profile 6) — sí

### Sub-funcionalidades / acciones
- Cambio de idioma ES/EN (persiste en `localStorage`).
- Solicitar código OTP (POST al backend).
- Navegar a olvido de número, signup, contacto y términos.
- Detección de modo oscuro por `prefers-color-scheme` o `localStorage.theme` para variar el logo.

---

## Técnico

### Componentes
- `src/components/pages/Login.jsx` — pantalla principal de login.
- `src/components/Migrar/componentes/Inputs/InputPhone/InputPhone` — input de teléfono con selector de país.
- `src/components/atoms/Buttons/ButtonPrimary`, `ButtonOutline`, `ButtonLinkInline` — botones del layout.
- `src/components/theme/Barberlytics/pages/Container.jsx` — layout padre que inicializa i18n y el modo oscuro.

### Estado y contextos
- `useState`: `error`, `loader`, `language`.
- `useForm` (react-hook-form) para validar y capturar `fuser`.
- No consume contextos propios; sí usa `react-i18next` (`useTranslation("global")`).

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| POST  | `{urlBackend}/login` | Al enviar el formulario | Body: `{ fuser }`. Respuesta `success` guarda `phone` y navega a OTP. Código `0005` en error → pantalla `blocked`. |

### Dependencias externas
- `axios` para llamadas HTTP.
- `react-hook-form` para validación.
- `react-i18next` para traducciones.
- MUI (`@mui/material`) para `Alert` y `CircularProgress`.
- Logo condicional por dark mode (`logo.png` / `logo_black.png`).

### Notas de implementación
- No hay integración de Firebase en esta pantalla; el OTP se solicita al backend propio.
- El token no se emite aquí, sólo se pide el envío del código. El almacenamiento del token ocurre en [[OTP Verification]].
- Se accede a `error.response.data.message` sin comprobar existencia — falla si `error.response` es `undefined` (edge case cuando el backend devuelve 500 sin body).
- Enlace cruzado: [[OTP Verification]], [[Signup]], [[Forgot Number]], [[Contact]], [[Blocked User]].
