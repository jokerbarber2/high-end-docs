# Dashboard — Overview

## Ruta

`/` — pantalla por defecto tras login. Renderiza `<DashboardTabs />`.

## Funcional

### Descripción
Punto de entrada de la aplicación. Muestra métricas del negocio agrupadas en 5 tabs (Business, Customers, Barbers, Marketing, AI Insights). Cada tab reutiliza el mismo componente `Home` con la prop `dashboardType`, cambiando qué cards se pintan.

### Flujos
1. El usuario abre `/`.
2. `DashboardTabs` construye las tabs según el `app.profile`.
3. Al hacer click en un tab, `TabsNavigationsList` cambia el `screen` y renderiza `<Home dashboardType="..." />`.
4. `Home` carga los filtros (`/dashboard/day/params`) y luego `sendRequest` trae la data (`/dashboard/day`) con `date`, `timezone`, `location_id`, `barber_id` y `period`.
5. Al cambiar `date`, `barberId`, `location` o `period` desde el `FilterDashboard`, se reejecuta `sendRequest`.

**Flujos alternativos / edge cases**
- Tab `ai`: sobre-escribe los params — siempre pide los últimos 3 meses (`period: 'custom'`, `date_from = today - 3 months`, `date_to = today`) y anula el filtro de barbero.
- Perfil barbero (5 o 6): fuerza `barber_id = userId` decodificado del JWT y oculta el selector de barbero (ver `FilterDashboard` y `barberId` memo en `Home.jsx:91`).
- Cambio de idioma (`i18n.language`) reejecuta `updateChartsData` para retraducir labels.

### Roles con acceso
- **Owner** (profile 1) — sí, 5 tabs.
- **Admin** (profile 2) — sí, 5 tabs.
- **Manager** (profile 3) — sí, 5 tabs.
- **Receptionist** (profile 4) — sí, 5 tabs.
- **Barber** (profile 5) — sí, sólo 3 tabs (Business, Customers, Barbers).
- **Barber self-employed** (profile 6) — sí, sólo 3 tabs.

### Sub-funcionalidades / acciones
- Cambio de tab (Business / Customers / Barbers / Marketing / AI).
- Filtros globales del dashboard: location, barber, date, period.
- Modales informativos por card (`infoNotification` → `CentralModal`).

---

## Técnico

### Componentes
- `src/components/Migrar/screens/Dashboard/DashboardTabs.jsx` — orquestador de tabs. Arma el array `actions` según el perfil (barberos ven 3 tabs, no-barberos ven 5). Renderiza `<HeaderScreen />` + `<TabsNavigationsList />`.
- `src/components/Migrar/screens/Dashboard/Home.jsx` — contenedor de todos los widgets del dashboard. Recibe `dashboardType` y usa `showCard(cardId)` para decidir qué cards pintar. 1576 líneas — incluye la lógica de fetch, transformaciones y `<SmartSuggestions />` embebido para el tab AI.
- `src/components/Migrar/componentes/FilterDashboard/FilterDashboard.jsx` — barra de filtros superior.
- `src/components/atoms/Tabs/TabsNavigationsList.jsx` — pestañas MUI.
- `src/components/atoms/CentralModal/CentralModal.jsx` — modal informativo lanzado por `infoNotification`.

### Estado y contextos
- Contextos: `AppContext` (perfil, timezone, locationId, permissions), `useLocation` (screen inicial).
- Estado clave: `dataDash` (respuesta bruta), `chartsData` (derivadas), `salesData`, `incomeData`, `appointmentsData`, `appointmentsClientsData`, `barberPreferenceData`, `teamData`, `totalNetTeam`, `period`, `date`, `selectedBarber`, `selectedLocation`, `paramsOk`, `optionsVisible`, `modalTitle`, `modalDescription`.
- Hook propio: `useFetch` (`../../../../hooks/useFecth`) — wrapper de `HandlerApp`.
- Decodifica el `userId` desde el JWT (`localStorage.getItem("token")`, doble `atob`) para forzar filtros en perfiles barbero.

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| GET | `/dashboard/day/params` | On mount (`getParams`) | Devuelve `locations` y `barbers` para el filtro. |
| GET | `/dashboard/day` | Al cambiar filtros | Objeto con todas las secciones (sales, income, transactions, appointments, distributionPayment, physicalSale, salesServices, salesProducts, appointmentRequestTime, hourWithMostTraffic, appointmentsByBookingMethod, appointmentsByTypeOFClient, bookingPreference, totalNetTeam, digitalChannels, campaignPerformance, conversionByChannel, newVsReturning, fovDistribution, healthScore, clientRiskAlerts, capacityHeatmap, discountsAndRefunds). |
| GET | `/dashboard/suggestions` | Al montar el tab AI (lazy) | Devuelve `suggestions[]` — renderizadas por `<SmartSuggestions />`. |

### Redistribución de cards (`showCard`)

`Home.jsx:55-82` define 5 `Set`s con los IDs de card y `showCard(cardId)` retorna true si pertenece al tab actual:

- **business**: `kpiAverageTicket`, `kpiCancellationRate`, `kpiTipsRate`, `sales`, `income`, `transactions`, `discountsAndRefunds`, `distributionPayment`, `physicalSale`, `salesServices`, `salesProducts`, `appointments`, `appointmentRequestTime`, `hourWithMostTraffic`, `schedulingMethod`.
- **customers**: `kpiRetentionRate`, `kpiAvgIncomePerClient`, `kpiOnlineBookingRate`, `kpiWalkinRate`, `appointmentsByTypeOfClient`, `newVsReturning`, `fovDistribution`, `barberPreference`.
- **barbers**: `kpiTeamTotal`, `kpiTeamPreferenceRate`, `totalNetTeam`.
- **marketing**: `kpiOnlineBookingRateMkt`, `kpiBestChannel`, `digitalChannels`, `campaignPerformance`, `conversionByChannel`.
- **ai**: `healthScore`, `clientRiskAlerts`, `capacityHeatmap` (renderizados en su propio bloque JSX, no por `showCard`; además `<SmartSuggestions />`).

### Dependencias externas
- `recharts` (BarChart, PieChart, Pie, Cell, ResponsiveContainer) — usado en `hourWithMostTraffic`.
- `moment-timezone` — para `date` y timezone.
- `react-i18next` — labels y modales informativos.

### Notas de implementación
- El archivo `Home.jsx` mezcla lógica de 5 tabs; ~1576 líneas — candidato a refactor en sub-componentes por tab.
- Hay un bloque grande de código comentado (líneas 433-509) que corresponde a versiones previas de `useEffect` reemplazadas por `useMemo`.
- El tab AI se renderiza en un branch separado (`dashboardType === "ai"`) fuera de la grilla estándar.
- Enlaces cruzados: [[Business Tab]], [[Customers Tab]], [[Barbers Tab]], [[Marketing Tab]], [[AI Insights Tab]], [[Widgets]].
