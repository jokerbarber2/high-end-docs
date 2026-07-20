# Sales Taxes

## Ruta

`/sales-taxes`

## Funcional

### Descripción
Gestión de grupos de impuestos operativos aplicables a productos y servicios. Un `taxgroup` agrupa uno o más `tax` con su porcentaje. Los grupos se listan en cards con edición/borrado.

### Flujos
1. Usuario entra a `/sales-taxes`.
2. `GET settings/taxesgroup` devuelve la lista con `taxes[]` anidados.
3. Se muestran cards con nombre y todas las tasas ("Rates: IVA 19%, ...").
4. Click "Add new" → `RightModal` con `BodyTaxesModal` (form para crear/editar grupo con múltiples rates).
5. `handleSubmit` en el modal se dispara vía `setIsSubmit(randomNumber)` desde el botón "Save" del footer.
6. Click "Edit" en card → mismo modal con `selectedTaxGroup`.
7. Delete → `CentralModal` de confirmación → `DELETE settings/taxesgroup/:id`.

**Flujos alternativos / edge cases**
- Sin grupos: `EmptyState` con imagen `taxes`.
- Log `console.log(data, "dataaa")` presente en producción (deuda).

### Roles con acceso
- **Owner / Admin / Manager** — según `SettingsScreen`.
- **Barbers** — no.

### Sub-funcionalidades / acciones
- Add / Edit / Delete grupo de impuestos.

---

## Técnico

### Componentes
- `src/components/Migrar/screens/Settings/TaxesScreen.jsx`.
- `src/components/atoms/RightModal/BodyTaxesModal.jsx`.
- `RightModal`, `CentralModal`, `CardEditAndDelete`, `EmptyState`.

### Estado y contextos
- Estado local: `data`, `id` (a borrar), `isSubmit`, `isModalVisible`, `isModalCancel`, `selectedTaxGroup`, `showResult`.

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| GET   | `settings/taxesgroup` | On mount | Devuelve grupos con `taxes[]`. |
| DELETE| `settings/taxesgroup/:id` | Al confirmar borrar | — |

### Dependencias externas
- `react-i18next`.

### Notas de implementación
- **Duplica funcionalidad** con `/configuration/taxesgroup` (`TaxesGroup.jsx`), que es la versión antigua con `DataTable`. Ver [[Taxes Group]].
- Enlaces cruzados: [[Settings Root]], [[Taxes Group]], [[Sales Pricing]].
