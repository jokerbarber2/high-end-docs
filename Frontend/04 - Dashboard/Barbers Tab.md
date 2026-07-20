# Dashboard — Barbers Tab

## Ruta

`/` (tab 2) — `<Home dashboardType="barbers" />`.

## Funcional

### Descripción
Ranking del equipo: total neto del día y detalle de venta por barbero, más KPI de lealtad al barbero.

### Flujos
Idem [[Business Tab]]: filtros globales reejecutan `/dashboard/day`. En perfiles barbero (5 y 6), sólo se ven a sí mismos.

### Roles con acceso
- Todos los perfiles (1-6). En barberos, `barber_id` se fija al `userId` autenticado, por lo que sólo verán su propia línea.

### Cards visibles

**KPIs derivados (frontend)** — `Home.jsx:679-686`:
- **kpiTeamTotal** — total neto agregado (`data.totalNetTeam.total_day`), mostrado como currency en KpiCard.
- **kpiTeamPreferenceRate** — `preference / (preference + without_preference) * 100`. Refleja qué % de las citas fueron con barbero preferido.

**Cards con data del backend**:
- **totalNetTeam** — RankingBar con la lista de barberos ordenados por venta del día. Fuente: `data.totalNetTeam.barbers[]` con `{user_id, barber_name, barber_level, photo, sales: {total, percentage_of_day}}`.

---

## Técnico

### Componentes
- `src/components/Migrar/screens/Dashboard/Home.jsx` — cards renderizadas en la primera columna.

### Estructura de la respuesta esperada
```
data.totalNetTeam = {
  total_day: number,
  barbers: [
    {
      user_id, barber_name, barber_level, photo,
      sales: { total, percentage_of_day }
    }
  ]
}
```

### Endpoints consumidos
| Verbo | Ruta | Cuándo |
|-------|------|--------|
| GET | `/dashboard/day` | Al cambiar filtros. |

### Notas de implementación
- Si `barber_level === "No level"`, se muestra la key de traducción `levelComponent.noLevel`.
- Enlaces cruzados: [[Overview]], [[Widgets]], [[Business Tab]].
