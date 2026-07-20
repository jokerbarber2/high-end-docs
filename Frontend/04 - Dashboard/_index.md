# Dashboard

Métricas, KPIs y analítica del negocio. Punto de entrada por defecto de la aplicación (`/`).

## Contenido

- [[Overview]] — cómo `DashboardTabs` orquesta los 5 tabs.
- [[Business Tab]] — KPIs y cards del tab Business (ventas, ingresos, transacciones, appointments, etc.).
- [[Customers Tab]] — retención, tipo de cliente, preferencia de barbero, FOV.
- [[Barbers Tab]] — totales del equipo y ranking por barbero.
- [[Marketing Tab]] — canales, campañas, conversión, new vs returning.
- [[AI Insights Tab]] — health score, alertas de riesgo, heatmap de capacidad, smart suggestions.
- [[Widgets]] — inventario de widgets reusables (KpiCard, DonutChart, RankingBar, StackedSegmentBar).
- [[Widgets Preview]] — ruta oculta de preview para validación visual.

## Endpoints principales

| Verbo | Ruta | Uso |
|-------|------|-----|
| GET | `/dashboard/day/params` | Filtros iniciales (locations, barbers). |
| GET | `/dashboard/day` | Data completa del dashboard según filtros. |
| GET | `/dashboard/suggestions` | Smart suggestions (solo tab AI). |

## Roles con acceso

- Los 5 tabs se ven para Owner / Admin / Manager / Receptionist (profiles 1-4).
- Barber / Barber self-employed (profiles 5-6) sólo ven Business, Customers y Barbers. El `barber_id` se fuerza al `userId` autenticado.
