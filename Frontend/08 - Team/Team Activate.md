# Team Activate

## Ruta

`/team/activate`

## Funcional

### Descripción
Permite activar/desactivar miembros del equipo (barberos y managers) dentro de la ubicación seleccionada. Es la interfaz para vincular un usuario del negocio a una sucursal concreta sin necesidad de recrearlo.

### Sub-tabs
1. **Barbers** (`BarbersActivateScreen`) — barberos disponibles y su estado activo por ubicación.
2. **Managers** (`ManagersActivateScreen`) — managers/receptionists disponibles y su estado.

### Flujos
1. Se lee `?tab=` o `screen` de los params para tab inicial.
2. Cada sub-tab carga la lista del equipo y muestra su estado por ubicación.
3. Toggle → llama al endpoint correspondiente para activar/desactivar en la ubicación (`team/barbers/*/active`, `*/inactive` o `team/managers/*` equivalentes).

**Flujos alternativos / edge cases**
- Requiere acceso desde [[Barbers List]] con `locationId` activo (allí se filtra la opción de "Active team").

### Roles con acceso
- Requiere `app.permissions["team/barbers"].includes("update")` y `app.locationId` seleccionado.

### Sub-funcionalidades / acciones
- Toggle activo por barbero.
- Toggle activo por manager/receptionist.

---

## Técnico

### Componentes
- `src/components/Migrar/screens/Team/TeamActivate/ActivateTabs.jsx` — orquestador.
- `BarbersActivateScreen.jsx`, `ManagersActivateScreen.jsx` — sub-tabs.
- `Migrar/HeaderScreen/HeaderEditScreen`.
- `atoms/Tabs/TabsNavigationsList`.

### Estado y contextos
- `useState`: `actions`, `activeTab`.
- `useSearchParams` — parámetro `tab`.
- `useParams` — parámetro `screen`.

### Endpoints consumidos
Cada sub-tab llama sus propios endpoints (activar/desactivar por barbero/manager). Ver [[Barber View]] para el patrón de `PUT team/barbers/:id/active` y `/inactive`.

### Dependencias externas
- `react-router-dom`.
- `react-i18next`.

### Notas de implementación
- Componente muy delgado; toda la lógica vive en los sub-tabs.
- Enlaces cruzados: [[Barbers List]], [[Barber View]].
