# Dashboard — Widgets Preview

## Ruta

`/dashboard/widgets-preview` — ruta oculta, no linkeada en la UI (no aparece en el sidebar). Se accede escribiendo la URL manualmente.

## Funcional

### Descripción
Pantalla de preview / validación visual de los 4 widgets del dashboard ([[Widgets]]). Renderiza cada uno con datos fake en múltiples variantes (loading, empty, con tone success/warning/danger, etc.) tanto en light como en dark mode. Sirve para validar el diseño antes de aplicarlo al dashboard real.

### Flujos
1. El usuario navega a `/dashboard/widgets-preview`.
2. Ve las 4 secciones: KpiCard, DonutChart, RankingBar, StackedSegmentBar — cada una con varios ejemplos.

### Roles con acceso
- Todos los perfiles autenticados. La ruta está dentro del layout autenticado (`<App />`) pero no tiene checks adicionales.

### Sub-funcionalidades / acciones
- Ninguna interactividad — pantalla puramente visual.

---

## Técnico

### Componentes
- `src/components/Migrar/screens/Dashboard/widgets/DashboardWidgetsPreview.jsx` — instancia cada widget con múltiples data fixtures.
- `src/components/Migrar/screens/Dashboard/widgets/DashboardWidgetsPreview.css` — estilos del layout de preview.

### Estado y contextos
- Ninguno.

### Endpoints consumidos
- Ninguno.

### Dependencias externas
- Los mismos widgets: [[Widgets]].

### Notas de implementación
- Es una utilidad de dev, no producto final. Autor: Carlos Mendez.
- Podría considerarse moverlo a un Storybook o similar en el futuro.
- La ruta está declarada en `src/router/Router.jsx:310`.
- Enlaces cruzados: [[Widgets]].
