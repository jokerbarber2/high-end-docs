# Storages

## Ruta

`/inventory/storages` — listado
`/inventory/storages/view/:id` — vista
`/inventory/storages/create` — crear
`/inventory/storages/edit/:id` — editar

## Funcional

### Descripción
CRUD de almacenes (bodegas). Representan lugares físicos donde se guarda inventario y se asocian a productos y sucursales.

### Flujos
1. Listado: `GET inventory/storages`.
2. Acciones estándar: view/update/delete/active/inactive/refresh.
3. Formulario: nombre, tipo (storage_type), país/estado/ciudad, dirección, código postal, delivery time.
4. `POST inventory/storages` / `PUT inventory/storages/:id`.

**Flujos alternativos / edge cases**
- Params `?action=getParamsUpdate`: tipos de storage, countries, locations, barbers.
- Cascada país → estados → ciudades.

### Roles con acceso
- `inventory/storages` en `app.permissions`.

### Sub-funcionalidades / acciones
- CRUD almacén, activar/desactivar.

---

## Técnico

### Componentes
- `src/components/pages/Storages/Storages.jsx` — listado.
- `src/components/pages/Storages/StoragesForms.jsx` — create/edit.
- `src/components/pages/Storages/StoragesView.jsx` — detalle.
- `src/utils/BoldSelectValidated.jsx`.
- `react-data-table-component`.

### Estado y contextos
- `useState`: `data`, `formData` (storage_name, storage_type, country/state/city_code, storage_address, storage_zipcode, storage_delivery_time), params, `permissions`, `menus`.
- `useContext(AppContext)` — `app.permissions`, `app.menus`.
- `react-hook-form`.
- Hooks: `useFetch`, `HandlerApp`.

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| GET | `inventory/storages` | Listado | — |
| GET | `inventory/storages/:id` | View / Edit | — |
| GET | `inventory/storages?action=getParamsUpdate` | Al abrir form | Params. |
| POST | `inventory/storages` | Crear | — |
| PUT | `inventory/storages/:id` | Editar / active / inactive | Toggle body `{action:'updateStatus', status}`. |
| DELETE | `inventory/storages/:id` | Delete | — |

### Dependencias externas
- MUI (`TextField`), `react-hook-form`, `react-i18next`.

### Notas de implementación
- Se referencia en el tab Advanced de [[Product Form]] para asignar la ubicación física.
- Enlaces cruzados: [[Products]], [[Product Form]].
