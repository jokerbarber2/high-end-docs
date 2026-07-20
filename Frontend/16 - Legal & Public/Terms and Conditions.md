# Terms and Conditions

## Ruta

`/terms/terms-and-conditions`

## Funcional

### Descripción
Pantalla pública que muestra los Términos y Condiciones legales de la plataforma. Se puede acceder sin autenticación (desde el link en el login) o durante el flujo de aceptación de políticas del signup/verify OTP. El texto proviene del backend y se puede consultar en español o inglés.

### Flujos
1. Usuario navega a `/terms/terms-and-conditions` (o click desde login).
2. Se lee `localStorage.language` (default `es`).
3. `GET configuration/public-policies` devuelve ambos tipos de políticas.
4. Se filtra el registro con `policy_type === "Terms and Conditions"` y se muestra `policy_content_spanish` o `policy_content` según el idioma.
5. El HTML se inyecta con `dangerouslySetInnerHTML` en `.text-links-policies-barber`.
6. Botones inferiores:
   - "Continue" → navega a `/terms/privacy-policies`.
   - "Back" → navega a `/authenticate`.
7. Selector de idioma superior derecho (ES/EN) refresca la vista.
8. Botón flotante `?` en el footer navega a `/authenticate/contact`.

**Flujos alternativos / edge cases**
- Si el backend responde error → SweetAlert con `error.data.message`.
- El código guarda todo el objeto de policies y sobre-escribe `TyC` con el último match del loop (funciona porque solo hay uno).

### Roles con acceso
- **Público** — cualquier persona sin sesión.

### Sub-funcionalidades / acciones
- Cambiar idioma.
- Navegar a Privacy Policies.
- Volver a login.
- Abrir contacto.

---

## Técnico

### Componentes
- `src/components/pages/TermsAndConditionsScreen.jsx`.
- `src/components/atoms/Buttons/ButtonPrimary`, `ButtonLink`.
- `src/components/theme/Barberlytics/pages/Container.jsx` — layout con i18n + dark mode.

### Estado y contextos
- Estado local: `loader`, `language`, `TyC`.
- Sin `AppContext` (pantalla pública sin login).

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| GET   | `configuration/public-policies` | On mount | Endpoint público, sin auth. Devuelve `Terms and Conditions` y `Privacy Policies`. |

### Dependencias externas
- `axios` directo (sin `useFetch`).
- `sweetalert2` para errores.
- `react-i18next`, `react-router-dom`, MUI `CircularProgress`.

### Notas de implementación
- Usa `env.urlBackend` directo — cualquier cambio de host requiere rebuild.
- Footer con Webtronick attribution — ver [[Footer]].
- Enlaces cruzados: [[Privacy Policies]], [[Policies]] (editor).
