# Sales Pricing

## Ruta

`/sales-pricing`

## Funcional

### Descripción
Configuración de la moneda operativa de la sucursal y del criterio de precios con o sin impuesto incluido. Los productos y servicios usan estos valores para calcular totales en checkout.

### Flujos
1. Usuario entra a `/sales-pricing`.
2. `GET settings/pricing/params` devuelve el catálogo de currencies.
3. `GET settings/pricing` devuelve la configuración actual.
4. Selecciona currency y elige entre "Precio sin impuesto" (0) o "Precio con impuesto incluido" (1).
5. Guardar → `PUT settings/pricing`.

**Flujos alternativos / edge cases**
- Si no hay data previa, `price_tax_included = 0` por defecto.
- El toggle es visual custom (dos radios con `.checkbox-pricing-active`).

### Roles con acceso
- **Owner / Admin / Manager / Receptionist** — según permisos (visible en `SettingsScreen`).
- **Barbers** — no.

### Sub-funcionalidades / acciones
- Cambiar moneda.
- Toggle "Include tax in price".

---

## Técnico

### Componentes
- `src/components/Migrar/screens/Settings/SettingsPricingScreen.jsx`.
- `InputSelect`, `HeaderViewScreen`.

### Estado y contextos
- `AppContext` — `app.locationId`.
- `useForm` (react-hook-form).
- Estado local: `selected`, `currencies`, `form`.

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| GET   | `settings/pricing/params` | On mount y al cambiar `locationId` | Devuelve `currencies`. |
| GET   | `settings/pricing` | Después de params | Config actual. |
| PUT   | `settings/pricing` | Al guardar | Envía `currency` y `price_tax_included`. |

### Dependencias externas
- `react-i18next`.

### Notas de implementación
- El estado `selected` (0 | 1) es el valor real; los radios visuales dependen de este entero.
- Enlaces cruzados: [[Settings Root]], [[Sales Taxes]], [[Service Charges]].
