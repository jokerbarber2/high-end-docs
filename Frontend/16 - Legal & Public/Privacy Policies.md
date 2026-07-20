# Privacy Policies

## Ruta

`/terms/privacy-policies`

## Funcional

### Descripción
Pantalla pública con la Política de Privacidad. Muy similar a [[Terms and Conditions]] en estructura, con el mismo endpoint pero filtrando por `policy_type !== "Terms and Conditions"` (es decir, cualquier política que no sea TyC — en la práctica, `Privacy Policies`).

### Flujos
1. Usuario navega a `/terms/privacy-policies`.
2. Lee idioma de `localStorage`.
3. `GET configuration/public-policies`.
4. Filtra el elemento cuyo `policy_type !== "Terms and Conditions"` → muestra `policy_content_spanish` o `policy_content`.
5. Botones:
   - "Continue" → navega a `/authenticate`.
   - "Back" → navega a `/terms/terms-and-conditions`.

**Flujos alternativos / edge cases**
- El filtro por `!== "Terms and Conditions"` es frágil: si el backend agrega otro tipo aparecería aquí. Debería filtrar por `=== "Privacy Policies"`.

### Roles con acceso
- **Público**.

### Sub-funcionalidades / acciones
- Cambiar idioma.
- Ver privacy content.
- Ir a terms o a authenticate.

---

## Técnico

### Componentes
- `src/components/pages/PrivacyPoliciesScreen.jsx`.
- Mismos átomos que [[Terms and Conditions]].

### Estado y contextos
- Estado local: `loader`, `language`, `privacy`.

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| GET   | `configuration/public-policies` | On mount | Endpoint público. |

### Dependencias externas
- `axios`, `sweetalert2`, `react-i18next`, MUI `CircularProgress`.

### Notas de implementación
- No usa `logoDark` (solo `logo`), a diferencia de TermsAndConditionsScreen.
- Enlaces cruzados: [[Terms and Conditions]], [[Policies]], [[Footer]].
