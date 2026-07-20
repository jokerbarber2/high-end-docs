# Barbers Lineup

## Ruta

`/team/barbers/lineup`

## Funcional

### Descripción
Configuración del orden en que se asignan los barberos para atención presencial (walk-in) y para reservas online. Tiene dos sub-tabs (Walk-in / Online), cada uno con su propio formulario de ordenamiento.

### Sub-tabs
1. **Walk-in** (`WalkinFormScreen`) — orden para clientes que llegan sin cita.
2. **Online** (`OnlineFormScreen`) — orden para reservas en línea.

### Flujos
1. Requiere `app.locationId`; si no lo hay redirige a `/team/barbers`.
2. Cada tab carga y edita su propio arreglo (`walkInForm`, `onlineForm`).
3. Al pulsar Save → `POST team/barbers/lineup/walkin-online` con:
   ```
   {
     online_form: onlineForm,
     walkin_form: walkInForm
   }
   ```
4. Éxito → toast + navega a `/team/barbers` (screen 0).

**Flujos alternativos / edge cases**
- Cancelar dispara modal desde `HeaderEditScreen`.
- El componente comparte estructura visual con [[Booking Lineup]].

### Roles con acceso
- Requiere `app.permissions["team/barbers/lineup/walkin-online"]` con `view`/`update`.

### Sub-funcionalidades / acciones
- Reordenar barberos por drag/drop (implementado en sub-forms).
- Guardar.

---

## Técnico

### Componentes
- `src/components/Migrar/screens/Team/LineUp/WalkinAndOnline/WalkinAndOnlineTabs.jsx` — orquestador.
- `WalkinFormScreen.jsx`, `OnlineFormScreen.jsx` — sub-forms.
- `Migrar/HeaderScreen/HeaderEditScreen`.

### Estado y contextos
- `useState`: `index`, `sendData`, `walkInForm`, `onlineForm`.
- `useContext(AppContext)` — `app.locationId`.
- `useFetch`, `HandlerApp`.

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| POST | `team/barbers/lineup/walkin-online` | Submit | Body `{online_form, walkin_form}`. |

Cada sub-form carga por su cuenta la lista actual del backend.

### Dependencias externas
- `react-router-dom`.
- `react-i18next`.

### Notas de implementación
- Autor: Victor Duran, 2025-02-01 (versión 1.1.0).
- Enlaces cruzados: [[Booking Lineup]], [[Barbers List]].
