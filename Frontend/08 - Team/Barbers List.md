# Barbers List

## Ruta

`/team/barbers`

## Funcional

### Descripción
Pantalla principal del módulo Team. Presenta el equipo con navegación por sub-tabs. Desde aquí se lanzan los flujos de creación de miembros (barbero por comisión, barbero por renta, super admin, local admin, receptionist), gestión de niveles, revisión de horarios y acceso a los lineups.

### Sub-tabs
1. **Barbers** (`BarberScreen`) — listado de barberos.
2. **Levels** (`LevelsScreen`) — niveles configurados. Se puede recargar con `reloadLevels`.
3. **Working Hours** (`WorkingHoursView`) — cronograma semanal (ver [[Working Hours]]).
4. **Managers** (`ManagersScreen`) — solo visible si `team/managers` incluye `view`.

### Flujos
1. Al entrar se calculan opciones de acción según permisos:
   - Create member (abre `RightModal` con `SimpleCardSelectable` por perfil).
   - Create level (abre `ModalLevelForm`).
   - Booking Line Up (navega a `/team/booking/lineup`).
   - Walk-in / Online Line Up (navega a `/team/barbers/lineup`).
   - Active team (navega a `/team/activate`, requiere `locationId`).
2. Modal de creación de miembro presenta las opciones permitidas por `app.profile`:
   - profile 3 (superAdmin) — visible si `app.profile <= 3`.
   - profile 4 (localAdmin) — visible si `app.profile <= 4`.
   - profile 7 (receptionist) — visible si `app.profile <= 4 || app.profile === 7`.
   - profile 5 (barber commission) y profile 6 (barber rent) — visibles si `app.profile <= 8`.
3. Al confirmar, navega a `/team/managers/create/{business|manager|receptionist}` o `/team/barbers/create/{commission|rent}` según selección.
4. Modal de nivel (`ModalLevelForm`) permite crear un nivel rápido. Al terminar, si el tab actual es "1" (Levels) recarga; sino navega a `/team/barbers?tab=1`.

**Flujos alternativos / edge cases**
- Sin `locationId` no permite acceder a lineups ni activate.
- Los tabs se generan dinámicamente en función de `app.permissions["team/managers"]`.

### Roles con acceso
Depende de `app.permissions["team/barbers"]`, `team/managers`, `team/levels`, `team/barbers/lineup`, `team/barbers/lineup/walkin-online`.
- **Owner / Local Admin / Manager** — acceso completo.
- **Receptionist** — parcial (según permisos).
- **Barber commission / rent** — pueden ver el listado si tienen `view`.

### Sub-funcionalidades / acciones
- Cambiar sub-tab (Barbers, Levels, Working Hours, Managers).
- Crear miembro (RightModal con perfiles).
- Crear nivel (`ModalLevelForm`).
- Navegar a lineups y activate.

---

## Técnico

### Componentes
- `src/components/Migrar/screens/Team/TeamListTabs.jsx` — orquestador.
- `Barbers/List/BarberScreen.jsx`, `Level/List/LevelsScreen.jsx`, `WorkingHours/WorkingHoursView.jsx`, `Managers/List/ManagersScreen.jsx` — sub-tabs.
- `TeamForms/ModalLevelForm.jsx` — modal de creación de nivel.
- `Migrar/componentes/simpleCardSelectable/SimpleCardSelectable` — cards seleccionables en el modal.
- `atoms/Tabs/TabsNavigationsList` — tabs.
- `Migrar/HeaderScreen/HeaderScreen` — cabecera + acciones.
- `atoms/RightModal/RightModal` — modal de creación (nota del código: usar este modal, no `RightModal2`).

### Estado y contextos
- `useState`: `options`, `actions`, `teamOptions`, `selectedProfile`, `optionsVisible`, `modalLevel`, `reloadLevels`.
- `useContext(AppContext)` — `app.permissions`, `app.profile`, `app.locationId`.
- `useLocation` → lee `state.screen` para tab inicial.
- `useSearchParams` — parámetro `tab` para reload de Levels.

### Endpoints consumidos
No hace llamados directos; cada sub-tab consume los suyos.

### Dependencias externas
- `react-router-dom` (`useNavigate`, `useLocation`, `useSearchParams`).
- `react-i18next`.

### Notas de implementación
- Autor: Johan Reyes, modificado por Paula Melo (2025-01-15).
- La creación de miembros pasa por [[Barber Commission Form]] / [[Barber Rent Form]] / [[Managers & Receptionists]] con `state: {profile}` en la navegación.
- Enlaces cruzados: [[Barber Commission Form]], [[Barber Rent Form]], [[Managers & Receptionists]], [[Barber Levels]], [[Working Hours]], [[Barbers Lineup]], [[Booking Lineup]], [[Team Activate]].
