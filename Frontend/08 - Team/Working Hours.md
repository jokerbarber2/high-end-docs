# Working Hours

## Ruta

`/team/workinghours` — declarado en el Router pero el elemento está vacío (`element: ""`). En la práctica se accede como sub-tab dentro de [[Barbers List]] (tab `team.workingHour`).

## Funcional

### Descripción
Vista de la agenda semanal del equipo (turnos) por ubicación. Muestra una tabla tipo grid con cada barbero como fila y cada día de la semana como columna, con los shifts (hora inicio–fin) por celda. Permite editar y eliminar shifts vía modales.

### Flujos
1. Al montar, `GET team/schedule?startDate={hoy}` → obtiene shifts de la semana actual y `startDayOfWeek` (configurado en settings).
2. Se calcula la fecha de inicio de semana según `startDayOfWeek` y la timezone del negocio.
3. Al navegar a otra semana (cambiando `startDate`), se hace nuevo `GET team/schedule?startDate={fecha}`.
4. Selector de ubicaciones filtra localmente el resultado.
5. Acciones por shift:
   - **Edit** (`handleEditShiftModal`) → RightModal con inputs de hora inicio/fin usando `react-hook-form`.
   - **Delete** (`handleDeleteShiftModal`) → CentralModal de confirmación.
6. Vacío: `EmptyState` con imagen.

**Flujos alternativos / edge cases**
- Idioma: `moment.locale(i18n.language)` para labels de días.
- Validación: si `endTime <= startTime`, se limpia `schedulemodified_end`.
- Los bloqueos y vacaciones estaban planeados como acciones (`blockShift`, `vacationsShift`) — comentadas.

### Roles con acceso
- Requiere `app.permissions["team/schedule"]` — no se filtra explícitamente en el componente actual (asume acceso desde [[Barbers List]]).

### Sub-funcionalidades / acciones
- Ver semana (navegación).
- Filtrar por ubicación.
- Editar shift.
- Eliminar shift.

---

## Técnico

### Componentes
- `src/components/Migrar/screens/Team/WorkingHours/WorkingHoursView.jsx` — pantalla.
- `src/components/Migrar/screens/Team/WorkingHours/WorkingHoursView.css` — estilos.
- `react-data-table-component` `DataTable`.
- `atoms/RightModal/RightModal2` (edición) y `atoms/CentralModal/CentralModal` (eliminación).
- `Inputs/InputSelect`, `InputSelectNoValidated`.
- `atoms/Buttons/ButtonPrimary`, `ButtonOutline`, `ButtonPrimaryInline`.
- `Migrar/componentes/emptyState/EmptyState`.
- `moment-timezone` con locale ES.

### Estado y contextos
- `useState`: `locations`, `selectedLocation`, `locale`, `data`, `filterData`, `startDate`, `startDateStr`, `tableColumns`, `modalVisible`, `deleteModalVisible`, `editModalBarber`, `startOfWeek`, `deleteTarget`, `showResult`.
- `useContext(AppContext)` — `app.timezone`, `app.locations`, `app.locationId`.
- `react-hook-form` para edición.
- `useFetch`, `HandlerApp`.

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| GET | `team/schedule?startDate={date}` | Mount / cambio semana / cambio location | Devuelve `data` y `startDayOfWeek`. |
| PUT/DELETE | (según acción) | Editar/eliminar shift | Implementado en handlers no mostrados aquí. |

### Dependencias externas
- `moment-timezone`.
- `react-data-table-component`.
- `react-hook-form`.
- `react-i18next`.

### Notas de implementación
- La ruta `/team/workinghours` está registrada en el Router pero sin componente (`element: ""`) — probablemente placeholder. El componente vive como tab.
- Está pensado para trabajar por ubicación seleccionada; sin `app.locationId` puede mostrar todas.
- Enlaces cruzados: [[Barbers List]].
