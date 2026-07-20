# Signup

## Ruta

`/authenticate/signup`

## Funcional

### Descripción
Formulario público para que un dueño de barbería cree su cuenta en Barberlytics. Recoge datos personales, de la compañía, país y timezone; al enviarlo se dispara el flujo OTP con el número que ingresó.

### Flujos
1. Usuario navega a `/authenticate/signup` desde el botón "Start Now" del Login.
2. Al montar, se hace `GET /signup` para cargar `timezones` y `countries` en los selects.
3. Usuario completa: `name`, `lastname`, `company_name`, `email`, `username` (teléfono), `howManyBarbers`, `country`, `timezone`.
4. Al enviar, se hace `POST /signup` con todo el body.
5. Si `success: true`, guarda `phone` (el `username`) en `localStorage` y navega a `/authenticate/verifyotp`.
6. Si falla, muestra `Alert` con mensaje traducido.

**Flujos alternativos / edge cases**
- Si `GET /signup` falla, no se pueden cargar países/zonas y el formulario queda inutilizable (no hay retry).
- Botón "back" regresa a `/authenticate`.
- Botón flotante de ayuda → `/authenticate/contact`.

### Roles con acceso
- **Owner** (profile 1) — sí (público, crea la cuenta del owner).
- **Admin** (profile 2) — no
- **Manager** (profile 3) — no
- **Receptionist** (profile 4) — no
- **Barber** (profile 5) — no
- **Barber (self-employed)** (profile 6) — no

### Sub-funcionalidades / acciones
- Cambio de idioma ES/EN.
- Cargar catálogos de país y timezone.
- Enviar solicitud de registro y disparar OTP.

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| GET   | `{urlBackend}/signup` | On mount | Trae `timezones` y `countries` para los selects. |
| POST  | `{urlBackend}/signup` | Al enviar | Body: `{ name, lastname, company_name, email, username, howManyBarbers, country, timezone }`. |

---

## Técnico

### Componentes
- `src/components/pages/SignUp.jsx` — formulario completo.
- `InputTextValidate`, `InputEmail`, `InputPhone`, `InputSelect` de `src/components/Migrar/componentes/Inputs/*`.
- `ButtonPrimary`, `ButtonLink` de `src/components/atoms/Buttons/*`.

### Estado y contextos
- `useState`: `loader`, `error`, `timezones`, `countries`, `language`.
- `useForm` (react-hook-form) — validaciones: nombres solo letras + acentos, email formato, teléfono via `InputPhone`, `howManyBarbers >= 0`.
- No consume contextos propios; sólo `useTranslation`.

### Dependencias externas
- `axios`, `react-hook-form`, `react-i18next`, MUI (`Alert`, `CircularProgress`).

### Notas de implementación
- **Bug**: en el `.then` con `success === false`, se referencia `error.response.data.message` pero `error` no existe en ese scope (sólo en el `.catch`). Genera `ReferenceError`.
- Se usa el mismo endpoint `POST /signup` para el flujo de trial (ver [[Buy Subscription]]) — la pantalla `BuySubscriptionScreen` reutiliza campos idénticos.
- Enlaces cruzados: [[Login]], [[OTP Verification]], [[Buy Subscription]].
