# Contact

## Ruta

`/authenticate/contact`

## Funcional

### Descripción
Formulario público de contacto/soporte. Permite a cualquier usuario (autenticado o no) contactar al equipo de Barberlytics por temas de ayuda: acceso bloqueado, no recibió el correo/OTP, dudas de suscripción, etc.

### Flujos
1. Usuario navega a `/authenticate/contact` desde cualquier pantalla pública (botón flotante de ayuda o desde Blocked/Forgot Number/Payment Declined).
2. Ingresa: `fullname`, `company`, `email`, `phone`, `description`.
3. Al enviar, se hace `POST /contact/support` con el body normalizado (email en minúsculas).
4. Si `success: true`, se muestra una pantalla de confirmación con botón verde "Sent" y link para volver al login.

**Flujos alternativos / edge cases**
- Botón "back" → `/authenticate`.
- Link en la pantalla de éxito → `/authenticate`.

### Roles con acceso
- **Owner** (profile 1) — sí
- **Admin** (profile 2) — sí
- **Manager** (profile 3) — sí
- **Receptionist** (profile 4) — sí
- **Barber** (profile 5) — sí
- **Barber (self-employed)** (profile 6) — sí
- Público sin cuenta — sí

### Sub-funcionalidades / acciones
- Envío del formulario a soporte.
- Cambio de idioma ES/EN.

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| POST  | `{urlBackend}/contact/support` | Al enviar | Body: `{ fullname, company, email, phone, description }`. Email se envía en minúsculas. |

---

## Técnico

### Componentes
- `src/components/pages/Contact.jsx` — pantalla completa.
- `InputTextValidate`, `InputEmail`, `InputPhone` de `src/components/Migrar/componentes/Inputs/*`.
- `ButtonPrimary`, `ButtonLink`.

### Estado y contextos
- `useState`: `loader`, `error`, `sendEmail`, `language`.
- `useForm` con validaciones (longitudes, pattern email, `description` min 10 / max 500).
- `useTranslation`.

### Dependencias externas
- `axios`, `react-hook-form`, `react-i18next`, MUI.

### Notas de implementación
- **Bug**: mismo patrón que otras pantallas de auth — en el `.then` con `success === false`, `setError(t(error.response.data.message))` referencia `error` fuera de scope.
- Enlaces cruzados: [[Login]], [[Blocked User]], [[Forgot Number]], [[Payment Declined]].
