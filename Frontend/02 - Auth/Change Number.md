# Change Number

## Ruta

`/change-number/:id`

## Funcional

### Descripción
Pantalla pública a la que aterriza el usuario desde el correo enviado por [[Forgot Number]]. Permite ingresar el nuevo número de teléfono para actualizar la cuenta identificada por el `:id` de la URL, y luego continúa con el flujo OTP.

### Flujos
1. Usuario abre el link recibido por correo → `/change-number/:id`.
2. Ve el título "Change phone" y un `InputPhone`.
3. Ingresa el nuevo número y presiona "Save".
4. Se hace `POST /change-number/:id` con `{ fuser }`.
5. Si `success: true`, guarda `phone` en `localStorage` y navega a `/authenticate/verifyotp` con `state: { sendCode: true }` (para que OTP muestre el banner "código reenviado").

**Flujos alternativos / edge cases**
- Error != 500 → muestra el mensaje traducido.
- Error 500 → muestra el mensaje raw sin traducir.
- Botón "Go to login" → `/authenticate`.
- Botón flotante de ayuda → `/authenticate/contact`.

### Roles con acceso
- **Owner** (profile 1) — sí
- **Admin** (profile 2) — sí
- **Manager** (profile 3) — sí
- **Receptionist** (profile 4) — sí
- **Barber** (profile 5) — sí
- **Barber (self-employed)** (profile 6) — sí
- Público (con link válido) — sí

### Sub-funcionalidades / acciones
- Cambiar número asociado a una cuenta.
- Cambio de idioma ES/EN.
- Navegar a login.

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| POST  | `{urlBackend}/change-number/:id` | Al enviar | Body: `{ fuser }`. El `:id` viene por URL (probablemente token/hash del correo). |

---

## Técnico

### Componentes
- `src/components/pages/ChangeNumberScreen.jsx` — pantalla completa.
- `InputPhone`, `ButtonPrimary`, `ButtonLink`.

### Estado y contextos
- `useState`: `loginForm` (no se usa, obsoleto), `loader`, `error`, `language`.
- `useParams` para `:id`.
- `useForm` para capturar `fuser`.
- `useTranslation`.

### Dependencias externas
- `axios`, `react-hook-form`, `react-i18next`, MUI.

### Notas de implementación
- El estado `loginForm` se declara y no se usa.
- El `error.response.data.message` en el `.catch` puede fallar si no hay `response` (network error). No hay guard.
- Enlaces cruzados: [[Forgot Number]], [[OTP Verification]], [[Login]].
