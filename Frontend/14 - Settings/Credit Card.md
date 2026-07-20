# Credit Card

## Ruta

`/credit-card`

## Funcional

### Descripción
Configuración del fee o recargo aplicado cuando el cliente paga con tarjeta de crédito. Se puede activar/desactivar, definir un nombre visible ("CC Fee", "Recargo Visa", etc.), un valor y su tipo (`%` o monto fijo `$`).

### Flujos
1. Usuario entra a `/credit-card`.
2. `GET settings/feecreditcard` devuelve la config (puede venir vacío → reset).
3. Toggle "Enable" (`settingfeecreditcard_enable`) habilita/deshabilita los inputs.
4. Ingresa nombre + rate + selecciona tipo (`0` = percentage, `1` = fixed).
5. Guardar → `POST settings/feecreditcard`.

**Flujos alternativos / edge cases**
- Si el rate es porcentaje (`cardType === 0`) valida `max: 100`.
- Si es fijo (`cardType === 1`) valida hasta 12 enteros y 2 decimales manualmente.
- Cuando `enable = 0` los inputs se deshabilitan.

### Roles con acceso
- **Owner / Admin / Manager** — según `SettingsScreen`.
- **Barbers** — no.

### Sub-funcionalidades / acciones
- Toggle enable/disable.
- Editar nombre, rate y tipo.

---

## Técnico

### Componentes
- `src/components/Migrar/screens/Settings/SettingsCreditCardScreen.jsx`.
- `InputSwitch`, `ButtonToggle`, `InputTextValidate`, `HeaderViewScreen`.

### Estado y contextos
- `AppContext` — `app.locationId`, `app.profile`.
- `useForm` con `watch` para `settingfeecreditcard_enable` y `settingfeecreditcard_type`.
- Estado local: `settingfeecreditcardType`, `form`.

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| GET   | `settings/feecreditcard` | On mount y al cambiar `locationId`/`profile` | Devuelve `data[0]` o vacío. |
| POST  | `settings/feecreditcard` | Al guardar | Parsea rate a float. |

### Dependencias externas
- MUI `Divider`, `react-hook-form`, `react-i18next`.

### Notas de implementación
- El `ButtonToggle` usa `valueButtonLeft={0}` y `valueButtonRight={1}` con iconos `fa-percent`/`fa-dollar-sign`.
- Enlaces cruzados: [[Settings Root]], [[Sales Pricing]], [[Payment Integration]].
