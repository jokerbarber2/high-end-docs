# Expenses

Índice del módulo de gastos. Barberlytics distingue entre gastos fijos (recurrentes: renta, servicios, etc.) y variables (compras puntuales). Se listan y gestionan por sucursal.

## Pantallas

- [[Expenses List]] — Listado principal `/expenses` con tabs Fixed y Variable.
- [[Expenses Fixed]] — Crear/editar/ver gasto fijo (`/expenses/fixed/*`).
- [[Expenses Variable]] — Crear/editar/ver gasto variable (`/expenses/variable/*`).

## Endpoints principales

| Recurso | Endpoint base |
|---------|---------------|
| Gastos fijos | `expenses/fixed` |
| Params gastos fijos | `expenses/fixed/params` (`expensefixed_frequencies`) |
| Gastos variables | `expenses/variable` |

## Permisos

Claves en `app.permissions`:
- `expenses` — CRUD unificado (view/create/update/delete). Nota: los sub-tipos usan la misma key `expenses` en el código actual (los comentarios muestran que anteriormente se pensó en `expenses/fixed` y `expenses/variables` separados).

## Notas

- Cada tab se carga independientemente al cambiar de perfil o sucursal.
- Los formularios usan `react-hook-form` con validación estándar y comparten `UploadGallery` para adjuntar facturas.
