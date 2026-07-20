# Delete Account

## Ruta

`interno` — no es una ruta independiente; es un modal dentro de `/settings` (`SettingsScreen`).

## Funcional

### Descripción
Permite al usuario eliminar permanentemente su cuenta de Barberlytics. Es una acción irreversible que requiere confirmación por texto (`delete account` en inglés o `eliminar cuenta` en español). Para el owner (`profile === 3`), el modal muestra advertencias extra sobre la suscripción y la imposibilidad de re-registrarse.

### Flujos
1. Usuario (barbero, receptionist, manager u owner) entra a `/settings`.
2. Ve el bloque "Delete Account" con borde rojo.
3. Click → se abre `CentralModal` con:
   - Título distinto según `app.profile === 3` (owner) o no.
   - Advertencias (irreversible, pérdida de suscripción, imposibilidad de reregistro para owner).
   - Input `InputTextValidate` con placeholder según idioma.
4. Usuario escribe la frase de confirmación exacta.
5. Click "Delete permanently":
   - Valida `isDeleteTextValid(value)` — case-insensitive contra `"delete account"` o `"eliminar cuenta"`.
   - Si no coincide → toast error `settings.deleteLabel`.
   - Si coincide → `DELETE unsuscribe-users/:userId` con body `{ confirmation_text: <texto> }`.
6. Al éxito → `window.location.href = '/authenticate'` (logout duro).

**Flujos alternativos / edge cases**
- El helper `getDeleteConfirmText()` mira `i18n.language?.startsWith('es')` para elegir el placeholder.
- El botón "Delete" tiene estilo custom rojo (`var(--light-secondary-red)`).
- El modal se cierra sin borrar si el usuario cancela.

### Roles con acceso
- **Manager (3)** — sí, con copy especial "OwnerTitle".
- **Receptionist (4)** — sí (bloque visible en la vista `profile === 3 || 4`).
- **Barbers (5, 6)** — sí (bloque visible en la vista `profile > 4`).
- **Owner (1) y Admin (2)** — **no** (el bloque no está en su rama del `SettingsScreen`).

### Sub-funcionalidades / acciones
- Confirmar texto y borrar.
- Cancelar.

---

## Técnico

### Componentes
- `src/components/Migrar/screens/Settings/SettingsScreen.jsx` — contiene el modal (líneas ~547-641).
- `src/components/atoms/CentralModal/CentralModal.jsx`.
- `src/components/Migrar/componentes/Inputs/InputText/InputTextValidate`.
- `ButtonOutline`, `ButtonPrimary`.

### Estado y contextos
- `AppContext` — `app.profile`, `app.company`.
- `useForm` — para el input de confirmación (con `validate` custom).
- Estado local: `showDeleteModal`, `deleteConfirmationText`.

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| DELETE| `unsuscribe-users/:userId` | Al confirmar | Envía `{ confirmation_text }`. |

### Dependencias externas
- `react-i18next`, `react-hook-form`.

### Notas de implementación
- El endpoint tiene typo backend: `unsuscribe-users` (correcto sería `unsubscribe-users`).
- Al éxito hace `window.location.href` para forzar full reload (evita estado stale en `AppContext`).
- No hay pantalla dedicada — todo vive en `SettingsScreen`. Si en el futuro se separa, va en su propia ruta.
- Enlaces cruzados: [[Settings Root]], `02 - Auth` (para el retorno a login).
