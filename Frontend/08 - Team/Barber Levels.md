# Barber Levels

## Rutas

- `/team/barber-level` — listado.
- `/team/barber-level/view/:id` — vista (implementada como modal).
- `/team/barber-level/create` — creación (modal).
- `/team/barber-level/edit/:id` — edición (modal).

## Funcional

### Descripción
CRUD de niveles de barbero. Cada nivel define un porcentaje de comisión y agrupa un número de barberos. Los niveles se usan luego para calcular pagos y priorizar asignaciones ([[Booking Lineup]] tiene un tab de "Level").

### Flujos
1. `GET team/barber-level` → tabla con nombre del nivel, número de barberos y comisión formateada como porcentaje.
2. Buscar por nombre, id o comisión.
3. Acción "create" → abre `BarberLevelsForm` como componente controlado (dialog `open/setOpen`).
4. Acción "view" → abre `BarberLevelsView` como dialog.
5. Acción "update" → abre `BarberLevelsForm` pasándole `levelId`.
6. Acción "delete" → `DELETE team/barber-level/:id`.
7. Acción "active/inactive" → `PUT team/barber-level/:id` con `{action:'updateStatus', status}`.

**Flujos alternativos / edge cases**
- Aunque las rutas `/team/barber-level/create` etc. existen, la interacción real ocurre por modal desde el listado.
- El sub-tab "Levels" en [[Barbers List]] usa `LevelsScreen` que es distinto pero comparte propósito.

### Roles con acceso
- Requiere `app.permissions["team/barber-level"]` con `view`/`create`/`update`/`delete`.

### Sub-funcionalidades / acciones
- Buscar.
- Crear, editar, ver, eliminar nivel (todo en modal).
- Refresh.

---

## Técnico

### Componentes
- `src/components/pages/BarberLevels/BarberLevels.jsx` — listado.
- `src/components/pages/BarberLevels/BarberLevelsForm.jsx` — modal create/edit.
- `src/components/pages/BarberLevels/BarberLevelsView.jsx` — modal view.
- `components/molecules/Header`.
- `react-data-table-component`.

### Estado y contextos
- `useState`: `data`, `permissions`, `menus`, `filters`, `open`, `openView`, `levelId`, `levelIdView`, `filterText`, `resetPaginationToggle`.
- `useContext(AppContext)` — `app.permissions[endpoint]`, `app.menus[parent]`.
- `useFetch`, `HandlerApp` (`formatPercent`, `actions2`, `tableRowEditProps`).

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| GET | `team/barber-level` | On mount | Lista. |
| GET | `team/barber-level/:id` | View / Edit (modal) | Detalle. |
| POST | `team/barber-level` | Submit create | — |
| PUT | `team/barber-level/:id` | Submit edit / status | — |
| DELETE | `team/barber-level/:id` | Delete | — |

### Dependencias externas
- `react-data-table-component`.

### Notas de implementación
- Existe también `LevelsScreen` embedded en [[Barbers List]] (tab Levels) más `ModalLevelForm`. Confirmar si esta pantalla (`/team/barber-level`) se sigue navegando directamente o quedó como fallback.
- Enlaces cruzados: [[Barbers List]], [[Booking Lineup]].
