# Team Commission

## Ruta

`/team-commission` — configuración de reglas de comisión para el equipo.

## Funcional

### Descripción
Pantalla de configuración de "qué se deduce" antes de calcular la comisión del barbero. Es un formulario con 4 checkboxes que determinan si al calcular la comisión sobre ventas se deducen descuentos, taxes, costo del servicio y costo del producto.

### Flujos
1. `sendRequest` → `GET commissions` → devuelve `data[0]` con los 4 flags `settingcommission_deduct_*`.
2. `filterData` popula el `form` local y llama `setValue` de react-hook-form.
3. El usuario marca/desmarca los checkboxes.
4. Botón "save" → `handleSubmitForm` → `POST commissions` con los 4 flags como 0/1 (convertidos desde booleans del form).

**Flujos alternativos / edge cases**
- Cambio de `app.locationId` o `app.profile` reejecuta `sendRequest`.
- Si `response.data` es vacío, el form queda con los defaults (todos en 0).

### Roles con acceso
- No hay check de perfil en el componente. Depende del acceso al item de sidebar (backend/permission `commissions`).

### Sub-funcionalidades / acciones
- Toggle "Deduct Discounts" — `settingcommission_deduct_discounts`.
- Toggle "Deduct Taxes" — `settingcommission_deduct_taxes`.
- Toggle "Deduct Service Cost" — `settingcommission_deduct_service_cost`.
- Toggle "Deduct Product Cost" — `settingcommission_deduct_product_cost`.
- Guardar.

---

## Técnico

### Componentes
- `src/components/Migrar/screens/Settings/CommissionsScreen.jsx` (176 líneas).
- `src/components/Migrar/HeaderScreen/HeaderViewScreen.jsx` — header estándar.

### Estado y contextos
- `AppContext` — `locationId`, `profile`.
- Estado local: `data`, `form` con los 4 flags.
- Hooks: `useForm` (react-hook-form), `useFetch`, `useTranslation`, `useNavigate` (importado pero no usado).

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| GET | `commissions` | On mount / cambio location/profile | Devuelve `data[0]` con los 4 flags. |
| POST | `commissions` | Al guardar | Body con 4 flags como 0/1. |

### Dependencias externas
- `react-hook-form`.
- `@mui/material` (Checkbox, Divider).

### Notas de implementación
- Bug HTML: línea 150 usa `<o>` (elemento inválido) en vez de `<p>`. Copy-paste error.
- Los `register(...)` de react-hook-form están duplicados con `checked` + `onChange` manuales que actualizan el `form` local — el `register` no aporta y podría eliminarse (ya no se usa el value de RHF).
- `id` state se declara pero nunca se setea (línea 21: `const [id] = useState();`).
- No hay validación del formulario (`errors` importado pero no se usa).
- Enlaces cruzados: [[Payroll]], [[Sales Tips]].
