# Service Charges

## Ruta

- `/settings/services-charges` — listado.
- `/settings/services-charges/create` — creación.
- `/settings/services-charges/:id` — edición.

## Funcional

### Descripción
Gestión de cargos extra que se pueden aplicar a servicios y/o productos en el checkout (ejemplo: recargo por procesamiento, service fee, cargo por sanitización). Permite definir cargos por porcentaje, monto fijo o ambos.

### Flujos
1. Owner entra a `/settings/services-charges` y ve la lista de cargos existentes en `CardEditAndDelete`.
2. Click "Create" → `/settings/services-charges/create` con formulario vacío.
3. Rellena `nombre`, elige si aplica a "Full sale" o "Solo items seleccionados" (services y/o products), decide si es "aplicable automáticamente en checkout", elige tipo de tasa (`fixed`, `percentage`, `both`) y valores.
4. Guardar → `POST settings/services-charges`.
5. Editar existente → `GET settings/services-charges/:id` → prellena → `PUT settings/services-charges/:id`.
6. Delete desde la card → `DELETE settings/services-charges/:id`.

**Flujos alternativos / edge cases**
- Si no hay cargos, muestra `EmptyState` con botón directo a crear.
- Si el porcentaje es > 100 el input marca error (validación `max: 100`).

### Roles con acceso
- **Owner** (profile 1) — sí.
- **Admin** (profile 2) — sí.
- **Manager / Receptionist** — según `app.permissions["settings/services-charges"]` (no cargado en el menú principal a estos perfiles).
- **Barbers** — no.

### Sub-funcionalidades / acciones
- Crear cargo.
- Editar cargo (mismo componente que create con `id` en la URL).
- Borrar cargo.
- Toggle "Apply automatically at checkout".
- Toggle "Apply only to selected items" con checkboxes services/products.

---

## Técnico

### Componentes
- `src/components/Migrar/screens/Settings/ServicesChargesScreen.jsx` — listado.
- `src/components/Migrar/screens/Settings/ServicesChargesForm.jsx` — form (create + edit).
- `src/components/atoms/Cards/CardEditAndDelete.jsx` — card de la lista.
- `src/components/Migrar/componentes/emptyState/EmptyState.jsx`.

### Estado y contextos
- `useForm` (react-hook-form) — validaciones de required, patrones numéricos, min/max.
- `AppContext` — `app.permissions`, `app.menus`.
- Estado local: `selectedSettings` (`charge_full_sale_value` | `charge_only_selected_items`), `selectedRate` (`fixed` | `percentage` | `both`), `selectedCheckboxes` (products/services/checkout).

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| GET   | `settings/services-charges` | On mount listado | — |
| GET   | `settings/services-charges/:id` | On mount edit | — |
| POST  | `settings/services-charges` | Al crear | — |
| PUT   | `settings/services-charges/:id` | Al editar | — |
| DELETE| `settings/services-charges/:id` | Desde card | — |

### Dependencias externas
- `react-hook-form`, `react-i18next`.

### Notas de implementación
- `processFormData` convierte booleanos a 0/1 antes de mandar al backend.
- Enlaces cruzados: [[Settings Root]], [[Sales Pricing]].
