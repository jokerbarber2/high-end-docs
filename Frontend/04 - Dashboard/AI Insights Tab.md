# Dashboard — AI Insights Tab

## Ruta

`/` (tab 4) — `<Home dashboardType="ai" />`.

## Funcional

### Descripción
Métricas derivadas por IA / análisis predictivo. Muestra un health score general del negocio, clientes en riesgo (churn, at-risk, overdue), un heatmap de capacidad por día/hora, y una lista de smart suggestions accionables.

### Flujos
1. Al montar el tab AI, `sendRequest` se sobre-escribe para forzar rango de 3 meses (`period='custom'`, `date_from = today - 3 months`, `date_to = today`), sin filtro de barbero.
2. Se ejecuta `GET /dashboard/day` y por separado `GET /dashboard/suggestions` (dentro del componente lazy `<SmartSuggestions />`).
3. El usuario ve 3 cards (health score, client risk alerts, capacity heatmap) + sección de smart suggestions agrupadas por categoría.

**Flujos alternativos / edge cases**
- Si `capacityHeatmap.cells` está vacío se muestra el mensaje `noAiData`.
- Si `clientRiskAlerts.alerts` está vacío se muestra el mismo `noAiData`.
- `SmartSuggestions` maneja loading spinner y estado vacío con checkmark verde (`noSuggestions`).

### Roles con acceso
- **Owner** (1) — sí.
- **Admin** (2) — sí.
- **Manager** (3) — sí.
- **Receptionist** (4) — sí.
- **Barber** (5) — no.
- **Barber self-employed** (6) — no.

### Cards visibles

- **healthScore** — SVG círculo con progreso `(health_score / 100)`. Debajo, 4 mini-KPIs: `completion_rate`, `retention_rate`, `no_show_rate`, `avg_ticket`. Color del arco: verde >=70, amarillo >=40, rojo <40.
- **clientRiskAlerts** — 3 chips resumen (churn, at_risk, overdue counts) + lista de hasta 10 alertas con nombre del cliente, foto, `days_since_last`, `fov_cycle`, badge de nivel de riesgo.
- **capacityHeatmap** — tabla heatmap 7 días x 13 horas (7am-19pm). Intensidad basada en `booking_count / max_count`. Tooltip por celda con conteo.

- **SmartSuggestions** (`Home.jsx:1392-1574`) — componente lazy embebido:
  - Agrupa sugerencias por sección: `business` (capacity, revenue), `clients` (retention), `growth` (marketing).
  - Cada sugerencia tiene `type` (critical, warning, info, success) y renderiza card con icono, badge de categoría, badge de severidad (`!!!`, `!!`, `!`), título, descripción y acción sugerida.
  - Los `title_key`, `description_key`, `action_key` se remapean a keys locales (`titleKeyMap`, `descKeyMap`, `actionKeyMap`) para traducción con `resolveText(...)`.

---

## Técnico

### Componentes
- `src/components/Migrar/screens/Dashboard/Home.jsx` — bloque `dashboardType === "ai"` (líneas 720-883) + subcomponente `<SmartSuggestions />` (líneas 1392-1574).

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| GET | `/dashboard/day` | Al montar tab AI | Params forzados: `period='custom'`, `date_from`, `date_to`, `barber_id: null`. |
| GET | `/dashboard/suggestions?timezone=&location_id=` | Al montar `<SmartSuggestions />` | Devuelve `data.suggestions[]`. |

### Estructura esperada
```
data.healthScore = {health_score, completion_rate, retention_rate, no_show_rate, avg_ticket}
data.clientRiskAlerts = {
  churn_count, at_risk_count, overdue_count,
  alerts: [{customer_name, customer_image, days_since_last, fov_cycle, risk_level}]
}
data.capacityHeatmap = {
  max_count,
  cells: [{day_of_week: 1-7, hour: 7-19, booking_count}]
}

// endpoint suggestions:
{
  suggestions: [
    {
      type: "critical"|"warning"|"info"|"success",
      category: "retention"|"capacity"|"revenue"|"marketing",
      title_key, description_key, action_key,
      title_params: {...}
    }
  ]
}
```

### Notas de implementación
- El `<SmartSuggestions />` está definido dentro del mismo archivo `Home.jsx` — no es lazy real (React.lazy), sino que hace su propio fetch al montar.
- Los mapas `titleKeyMap` / `descKeyMap` / `actionKeyMap` transforman `suggestions.foo` → `dashboard.suggestionsFoo` (namespace i18n).
- Categorías CSS hardcodeadas: `retention` (rojo), `capacity` (azul), `revenue` (amarillo), `marketing` (azul claro).
- Enlaces cruzados: [[Overview]], [[Marketing Tab]], [[Customers Tab]].
