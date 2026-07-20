# Dashboard — Marketing Tab

## Ruta

`/` (tab 3) — `<Home dashboardType="marketing" />`.

## Funcional

### Descripción
Analítica de canales y campañas. Mide reservas online, mejor canal por conversión, canales digitales que traen tráfico, performance de campañas y ranking de conversión por canal.

### Flujos
Igual que [[Business Tab]] — filtros globales.

### Roles con acceso
- **Owner** (1) — sí.
- **Admin** (2) — sí.
- **Manager** (3) — sí.
- **Receptionist** (4) — sí.
- **Barber** (5) — no (tab oculto por `DashboardTabs.jsx:39`).
- **Barber self-employed** (6) — no.

### Cards visibles

**KPIs derivados (frontend)** — `Home.jsx:668-700`:
- **kpiOnlineBookingRateMkt** — mismo valor que `kpiOnlineBookingRate` (Customers), replicado aquí para tener KPI en el header del tab.
- **kpiBestChannel** — canal con mayor `conversion_rate`. Muestra el nombre del canal + tasa formateada (`X.X%`).

**Cards con data del backend**:
- **digitalChannels** — RankingBar de reservas online por canal (`data.digitalChannels.channels[]` con `{channel, total_bookings, percentage}`). Total en el título (`data.digitalChannels.total`).
- **campaignPerformance** — RankingBar por campaña (`data.campaignPerformance.campaigns[]` con `{campaign, total_bookings, percentage}`). Campañas `'no_campaign'` se traducen como `noCampaign`.
- **conversionByChannel** — RankingBar mostrando `conversion_rate` (%) por canal (`data.conversionByChannel.channels[]` con `{channel, conversion_rate}`). NB: `Home.jsx:689` accede a `conversionByChannel` como array pero luego `Home.jsx:607` accede como `.channels`. Verificar consistencia backend.

---

## Técnico

### Componentes
- `src/components/Migrar/screens/Dashboard/Home.jsx` — cards renderizadas en la tercera columna.

### Endpoints consumidos
| Verbo | Ruta | Cuándo |
|-------|------|--------|
| GET | `/dashboard/day` | Al cambiar filtros. Mismo endpoint que [[Business Tab]]. |

### Estructura esperada
```
data = {
  digitalChannels:      { total, channels:  [{channel, total_bookings, percentage}] },
  campaignPerformance:  { total, campaigns: [{campaign, total_bookings, percentage}] },
  conversionByChannel:  { channels: [{channel, conversion_rate}] } // o array raíz
}
```

### Notas de implementación
- Hay inconsistencia en cómo se accede a `conversionByChannel`: para calcular `kpiBestChannel` se hace `reduce` sobre el array raíz (`Home.jsx:690`), pero para renderizar la RankingBar se lee `.channels` (`Home.jsx:607, 1290`). Uno de los dos accesos está bugueado.
- `empty state` de cada card muestra `t("dashboard.noMarketingData")`.
- Enlaces cruzados: [[Overview]], [[Widgets]], [[Customers Tab]], [[AI Insights Tab]].
