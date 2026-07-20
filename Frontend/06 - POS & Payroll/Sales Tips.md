# Sales Tips

## Ruta

`/sales-tips` — configuración de propinas del punto de venta.

## Funcional

### Descripción
Pantalla de configuración de tips (propinas) sugeridas al cerrar un checkout. Permite definir múltiples valores en modo `percent` (porcentaje) o `amount` (monto fijo), seleccionar cuál es la default y guardarla.

### Flujos
1. Al montar, `getParams` → `GET settings/tips/params` (para obtener el catálogo `tips`) y luego `sendRequest` → `GET settings/tips` para traer los tips ya configurados.
2. Los tips se agrupan localmente en `internData.percent[]` y `internData.amount[]`.
3. El toggle percent/amount cambia entre las dos listas visibles.
4. `AddMultipleTips` permite agregar/editar/eliminar tips.
5. Botón "save" → `handleSubmitForm` → `POST settings/tips` con el array combinado (sin filtrar por tipo, backend recibe percent y amount juntos).
6. Selector "tips default" + botón floppy → `handleUpdateForm` → `PUT settings/tips/default/:id` para marcar el tip por defecto.

**Flujos alternativos / edge cases**
- Cambio de `app.profile` resetea data, tips e `internData` a vacío y vuelve a llamar `getParams`.
- El toggle percent/amount ejecuta `handleFormTwo` que resetea `tip_value` a "".
- Tips sin `tip_value` (undefined o vacío) se filtran antes del POST.

### Roles con acceso
- Depende del permission `settings/tips` en `app.permissions`. El componente sólo lo consume para renderizado (`setPermissions` línea 44), pero no restringe acciones — cualquier usuario que llegue a la ruta puede editar.

### Sub-funcionalidades / acciones
- Agregar tip (percent o amount).
- Editar valor de tip existente.
- Eliminar tip.
- Marcar tip como default.
- Guardar cambios.

---

## Técnico

### Componentes
- `src/components/Migrar/screens/Tips/TipsScreen.jsx` (300 líneas).
- `src/components/Migrar/componentes/addMultipleTips/AddMultipleTips.jsx` — form array para tips.
- `src/components/Migrar/componentes/Inputs/InputSelect/InputSelect.jsx` — select del tip default.
- `src/components/atoms/Cards/BusinessDetails/CardBlueMessages.jsx` — nota informativa.
- `src/components/Migrar/HeaderScreen/HeaderViewScreen.jsx` — header.

### Estado y contextos
- `AppContext` — `permissions`, `profile`.
- Estado local: `data`, `tips` (catálogo), `option` (percent|amount), `permissions`, `typeOption`, `selectedTipId`, `internData: {percent: [], amount: []}`, `form`.
- Hooks: `useForm` (react-hook-form), `useFetch`, `useTranslation`, `useNavigate`.

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| GET | `settings/tips/params` | On mount / cambio de profile | Devuelve catálogo `tips` para el `InputSelect`. |
| GET | `settings/tips` | Después de `params` | Devuelve tips configurados. |
| POST | `settings/tips` | Al guardar | Body: array `[{tip_type, tip_value, tip_id?}]`. |
| PUT | `settings/tips/default/:id` | Al marcar default | Body: id. |

### Dependencias externas
- `react-hook-form`.
- `@mui/material` (Divider).

### Notas de implementación
- Hay dos `useEffect` que setean el mismo `internData` — uno lee de `data` (backend) y otro rehidrata el form con `setValue`. Ligeramente confuso.
- El `nav` está importado pero no se usa.
- Enlaces cruzados: [[Checkout Appointment]], [[Team Commission]].
