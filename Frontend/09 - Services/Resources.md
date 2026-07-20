# Resources

## Ruta

`/services/resources` — listado.
`/services/resources/view/:id` — vista (nota: en la práctica se abre como modal desde el listado con `openView`).
`/services/resources/create` — creación (modal desde listado).
`/services/resources/edit/:id` — edición (modal desde listado).

## Funcional

### Descripción
Recursos son elementos físicos o lógicos que se consumen o son requeridos para prestar un servicio (ej: silla, cabina, herramienta). Se asocian a servicios en el tab Advanced de [[Service Form]]. El listado y CRUD viven a nivel sucursal.

### Flujos
1. Al entrar valida que exista `app.locationId`. Si no, muestra alerta y no carga datos.
2. Carga `GET services/resources?location=<id>` y muestra tabla.
3. Botón "+" o menú abre `ResourcesForm` como Modal MUI para crear un recurso.
4. Acción view abre `ResourcesView` como Modal MUI.
5. Acción update abre el mismo `ResourcesForm` con datos precargados.
6. Acción delete llama `DELETE services/resources/:id`.
7. Toggle activo/inactivo: `PUT services/resources/:id` con `{action:'updateStatus', status: 0|1}`.

**Flujos alternativos / edge cases**
- Búsqueda por nombre o id.
- Sin sucursal: alerta y datos vacíos.
- Los subnavs del `NavLink` se generan desde `app.menus['Services']`.

### Roles con acceso
- Requiere permisos en `app.permissions["services/resources"]` (view/create/update/delete/active).

### Sub-funcionalidades / acciones
- Crear recurso (modal).
- Ver recurso (modal).
- Editar recurso (modal).
- Activar/desactivar.
- Eliminar.

---

## Técnico

### Componentes
- `src/components/pages/Resources/Resources.jsx` — listado + integración de modales.
- `src/components/pages/Resources/ResourcesForm.jsx` — formulario en Modal MUI.
- `src/components/pages/Resources/ResourcesView.jsx` — detalle en Modal MUI.
- `react-data-table-component` para la tabla.

### Estado y contextos
- `useState`: `data`, `permissions`, `menus`, `filters`, `open`, `openView`, `levelId`, `levelIdView`, `filterText`, `resetPaginationToggle`, `formData`, `title`.
- `useContext(AppContext)` — `app.permissions`, `app.menus`, `app.locationId`, `app.location`.
- Hooks: `useFetch`, `HandlerApp`.
- `react-hook-form` dentro del form.

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| GET | `services/resources?location=` | On mount / refresh | — |
| GET | `services/resources/:id` | Abrir view o edit | — |
| POST | `services/resources` | Crear | — |
| PUT | `services/resources/:id` | Editar / activar / desactivar | Body diferente según acción. |
| DELETE | `services/resources/:id` | Delete | — |

### Dependencias externas
- MUI (`Modal`, `TextField`, `IconButton`, `Box`, `Typography`), `react-hook-form`, `react-i18next`.

### Notas de implementación
- Aunque el router expone las rutas `create/edit/view`, la UI actual abre los formularios como modales desde el listado. Las rutas siguen accesibles.
- Filtros por tipo/ubicación están comentados en el markup (deuda técnica).
- Enlaces cruzados: [[Services List]], [[Service Form]] (tab Advanced consume estos recursos).
