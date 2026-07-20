# Blocked User

## Ruta

`/authenticate/blocked`

## Funcional

### Descripción
Pantalla informativa a la que se redirige al usuario cuando el backend devuelve el código de error `0005` durante el login (usuario bloqueado). Le indica que su cuenta está inhabilitada y le ofrece contactar soporte.

### Flujos
1. El usuario intenta iniciar sesión desde `/authenticate`.
2. El backend responde con `error.response.data.message === "0005"`.
3. La pantalla Login navega automáticamente a `/authenticate/blocked`.
4. El usuario ve el título y dos párrafos de explicación (`blockedUserComponent.subtitle1` y `subtitle2`).
5. Puede presionar "Request Help" → navega a `/authenticate/contact`.
6. Puede presionar "back" → navega a `/authenticate`.

**Flujos alternativos / edge cases**
- La pantalla también es accesible directamente por URL (no hay guard).
- Botón flotante de ayuda → `/authenticate/contact`.

### Roles con acceso
- **Owner** (profile 1) — sí (si su cuenta fue bloqueada)
- **Admin** (profile 2) — sí
- **Manager** (profile 3) — sí
- **Receptionist** (profile 4) — sí
- **Barber** (profile 5) — sí
- **Barber (self-employed)** (profile 6) — sí

### Sub-funcionalidades / acciones
- Cambio de idioma ES/EN.
- Ir a Contact.
- Volver a Login.

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| —     | —    | —      | Pantalla puramente informativa; no hace requests. |

---

## Técnico

### Componentes
- `src/components/pages/BlockedUser.jsx` — pantalla completa.
- `ButtonPrimary`, `ButtonLink`.

### Estado y contextos
- `useState`: `loader` (se declara pero nunca cambia), `language`.
- `useTranslation`.

### Dependencias externas
- `react-i18next`, MUI (`CircularProgress`).

### Notas de implementación
- El loader existe pero no se activa (código muerto).
- Enlaces cruzados: [[Login]], [[Contact]].
