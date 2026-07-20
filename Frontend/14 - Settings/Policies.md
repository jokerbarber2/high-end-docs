# Policies

## Ruta

`/configuration/policies`

## Funcional

### Descripción
Editor global de las políticas públicas de la plataforma: Términos y Condiciones y Políticas de Privacidad, en español e inglés. Estos textos se muestran en las pantallas públicas `/terms/terms-and-conditions` y `/terms/privacy-policies` y en el flujo de aceptación de políticas del login.

### Flujos
1. Usuario con permiso entra a `/configuration/policies`.
2. `GET configuration/policies?action=getCurrenciesPolicies` devuelve dos registros:
   - `policy_type === "Terms and Conditions"` — con `policy_content` (EN) y `policy_content_spanish` (ES).
   - `policy_type === "Privacy Policies"` — idem.
3. Se renderizan cuatro editores CKEditor4 (uno por combinación de tipo + idioma).
4. Botón "Submit" bajo cada bloque:
   - "Terms and Conditions" → `POST configuration/policies` con `policy_type: "Terms and Conditions"`.
   - "Privacy Policies" → mismo endpoint con `policy_type: "Privacy Policies"`.

**Flujos alternativos / edge cases**
- Los editores solo se renderizan cuando `CKEditorLoad === true` para evitar cargar sin contenido inicial.
- El copy pega en la vista "En esta sección podrás tener todo el control de tus Policies..." está en español mixto.

### Roles con acceso
- Depende de `app.permissions["configuration/policies"]`. Típicamente solo super-admin/owner.

### Sub-funcionalidades / acciones
- Editar TyC EN.
- Editar TyC ES.
- Editar Privacy EN.
- Editar Privacy ES.
- Guardar cada bloque independiente.

---

## Técnico

### Componentes
- `src/components/pages/Policies/Policies.jsx`.
- `ckeditor4-react` — `CKEditor` component.

### Estado y contextos
- `AppContext` — `app.permissions`, `app.menus`.
- Estado local: `editorContent`, `editorContentSpanish`, `editorContentPrivacy`, `editorContentPrivacySpanish`, `CKEditorLoad`.

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| GET   | `configuration/policies?action=getCurrenciesPolicies` | On mount | Devuelve ambos tipos. |
| POST  | `configuration/policies` | Al submit por bloque | Envía `policy_type`, `policy_content`, `policy_content_spanish`, `policy_active: 1`. |

### Dependencias externas
- `ckeditor4-react` — editor WYSIWYG.
- `react-i18next`.

### Notas de implementación
- Los métodos `handleEditorChange` reciben `(event, editor)` de CKEditor4.
- Enlaces cruzados: [[Terms and Conditions]], [[Privacy Policies]], [[Settings Root]].
