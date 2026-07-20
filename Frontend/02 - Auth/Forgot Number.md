# Forgot Number

## Ruta

`/authenticate/forgot-number`

## Funcional

### Descripción
Pantalla para recuperar el número asociado a una cuenta cuando el usuario ya no tiene acceso al teléfono. Envía un correo al email registrado con el link/instrucciones para cambiar el número.

### Flujos
1. Usuario navega desde el Login (link "Forgot Number?").
2. Ingresa su email en el `TextField` (patrón email + max 80 caracteres).
3. Presiona "Send Mail" — se hace `POST /forgot-number`.
4. Si `success: true`, la pantalla cambia a la vista "Check your email" con un `Alert` de éxito.
5. Desde esa vista puede reenviar el correo con el mismo botón o pedir ayuda directa.

**Flujos alternativos / edge cases**
- Botón "I can't get the email" → `/authenticate/contact`.
- Botón "back" → `/authenticate`.
- El backend puede devolver un correo asociado a la cuenta con el link para cambiar el número, que aterriza en `/change-number/:id` (ver [[Change Number]]).

### Roles con acceso
- **Owner** (profile 1) — sí
- **Admin** (profile 2) — sí
- **Manager** (profile 3) — sí
- **Receptionist** (profile 4) — sí
- **Barber** (profile 5) — sí
- **Barber (self-employed)** (profile 6) — sí

### Sub-funcionalidades / acciones
- Enviar correo con instrucciones.
- Reenviar (submit del mismo form desde la vista posterior).
- Ir a contacto si no llega el correo.

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| POST  | `{urlBackend}/forgot-number` | Al enviar | Body: `{ email }`. |

---

## Técnico

### Componentes
- `src/components/pages/ForgotNumber.jsx` — pantalla completa.
- MUI `TextField` (no usa `InputEmail`), con `register` de `react-hook-form`.
- `ButtonPrimary`, `ButtonOutline`, `ButtonLink` (atoms).

### Estado y contextos
- `useState`: `loader`, `error`, `language`, `sendEmail`, `email`, `showMessageSucces`.
- `useForm` para validación básica del email.
- `useTranslation` para i18n.

### Dependencias externas
- `axios`, `react-hook-form`, `react-i18next`, MUI.

### Notas de implementación
- **Bug**: en el `.then` con `success === false`, hace `setError(t(error.response.data.message))` pero `error` está fuera de scope (sólo definido en el `.catch`). Genera `ReferenceError`.
- El segundo formulario (vista "check your email") vuelve a llamar a `handleFormForgotNumber`, actuando como "reenviar" — no hay endpoint dedicado.
- Enlaces cruzados: [[Login]], [[Contact]], [[Change Number]].
