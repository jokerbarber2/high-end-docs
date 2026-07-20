# Booking Lineup

## Ruta

`/team/booking/lineup`

## Funcional

### Descripción
Configuración del orden en que se asignan las citas online (booking). Presenta dos criterios de ordenamiento: por **barbero** (orden manual entre barberos) y por **nivel** (usa los niveles definidos en [[Barber Levels]] para priorizar).

### Sub-tabs
1. **Barber** (`TeamLineUpFormScreen`) — orden por barbero individual.
2. **Level** (`LevelLineUpFormScreen`) — orden por nivel.

### Flujos
1. Requiere `app.locationId`; sin ella redirige a `/team/barbers`.
2. Cada tab carga su lista, permite reordenar y guarda el estado en `teamForm` o `levelForm`.
3. Al pulsar Save → `POST team/booking/lineup`:
   ```
   {
     team_form: teamForm,
     level_form: levelForm
   }
   ```
4. Éxito → navega a `/team/barbers` (screen 0).

**Flujos alternativos / edge cases**
- Cancelar dispara modal.
- Enlaza conceptualmente con [[Barber Levels]].

### Roles con acceso
- Requiere `app.permissions["team/barbers/lineup"]` con `view`/`update`.

### Sub-funcionalidades / acciones
- Reordenar (implementado en cada sub-form).
- Cambiar tab (Barber ↔ Level).
- Guardar ambos criterios en una sola petición.

---

## Técnico

### Componentes
- `src/components/Migrar/screens/Team/LineUp/Booking/BookingLineUpTabs.jsx` — orquestador.
- `TeamLineUpFormScreen.jsx`, `LevelLineUpFormScreen.jsx` — sub-forms.
- `Migrar/HeaderScreen/HeaderEditScreen`.

### Estado y contextos
- `useState`: `index`, `teamForm`, `levelForm`.
- `useContext(AppContext)` — `app.locationId`.
- `useFetch`, `HandlerApp`.

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| POST | `team/booking/lineup` | Submit | Body `{team_form, level_form}`. |

### Dependencias externas
- `react-router-dom`.
- `react-i18next`.

### Notas de implementación
- Estructura muy similar a [[Barbers Lineup]] pero con criterios distintos (nivel vs walk-in/online).
- Enlaces cruzados: [[Barbers Lineup]], [[Barber Levels]], [[Barbers List]].
