---
title: Dashboard — Overview
tags: [barberlytics, frontend, dashboard, feature]
updated: 2026-07-20
type: feature
---
# Dashboard — Overview

## Route

`/` — default screen after login. Renders `<DashboardTabs />`.

## Functional

### Description
Application entry point. Displays business metrics grouped into 5 tabs (Business, Customers, Barbers, Marketing, AI Insights). Each tab reuses the same `Home` component via the `dashboardType` prop, changing which cards are rendered.

### Flows
1. The user opens `/`.
2. `DashboardTabs` builds the tabs based on `app.profile`.
3. When a tab is clicked, `TabsNavigationsList` changes the `screen` and renders `<Home dashboardType="..." />`.
4. `Home` loads the filters (`/dashboard/day/params`) and then `sendRequest` fetches the data (`/dashboard/day`) with `date`, `timezone`, `location_id`, `barber_id`, and `period`.
5. When `date`, `barberId`, `location`, or `period` change from `FilterDashboard`, `sendRequest` re-runs.

**Alternative flows / edge cases**
- `ai` tab: overrides the params — always requests the last 3 months (`period: 'custom'`, `date_from = today - 3 months`, `date_to = today`) and clears the barber filter.
- Barber profile (5 or 6): forces `barber_id = userId` decoded from the JWT and hides the barber selector (see `FilterDashboard` and the `barberId` memo in `Home.jsx:91`).
- Language change (`i18n.language`) re-runs `updateChartsData` to re-translate labels.

### Roles with access
- **Owner** (profile 1) — yes, 5 tabs.
- **Admin** (profile 2) — yes, 5 tabs.
- **Manager** (profile 3) — yes, 5 tabs.
- **Receptionist** (profile 4) — yes, 5 tabs.
- **Barber** (profile 5) — yes, only 3 tabs (Business, Customers, Barbers).
- **Barber self-employed** (profile 6) — yes, only 3 tabs.

### Sub-features / actions
- Tab switching (Business / Customers / Barbers / Marketing / AI).
- Global dashboard filters: location, barber, date, period.
- Informational modals per card (`infoNotification` → `CentralModal`).

---

## Technical

### Components
- `src/components/Migrar/screens/Dashboard/DashboardTabs.jsx` — tab orchestrator. Builds the `actions` array based on the profile (barbers see 3 tabs, non-barbers see 5). Renders `<HeaderScreen />` + `<TabsNavigationsList />`.
- `src/components/Migrar/screens/Dashboard/Home.jsx` — container for all dashboard widgets. Receives `dashboardType` and uses `showCard(cardId)` to decide which cards to render. 1576 lines — includes fetch logic, transformations, and the embedded `<SmartSuggestions />` for the AI tab.
- `src/components/Migrar/componentes/FilterDashboard/FilterDashboard.jsx` — top filter bar.
- `src/components/atoms/Tabs/TabsNavigationsList.jsx` — MUI tabs.
- `src/components/atoms/CentralModal/CentralModal.jsx` — informational modal triggered by `infoNotification`.

### State & contexts
- Contexts: `AppContext` (profile, timezone, locationId, permissions), `useLocation` (initial screen).
- Key state: `dataDash` (raw response), `chartsData` (derived), `salesData`, `incomeData`, `appointmentsData`, `appointmentsClientsData`, `barberPreferenceData`, `teamData`, `totalNetTeam`, `period`, `date`, `selectedBarber`, `selectedLocation`, `paramsOk`, `optionsVisible`, `modalTitle`, `modalDescription`.
- Custom hook: `useFetch` (`../../../../hooks/useFecth`) — wrapper around `HandlerApp`.
- Decodes the `userId` from the JWT (`localStorage.getItem("token")`, double `atob`) to force filters for barber profiles.

### Endpoints consumed
| Verb | Route | When | Notes |
|-------|------|--------|-------|
| GET | `/dashboard/day/params` | On mount (`getParams`) | Returns `locations` and `barbers` for the filter. |
| GET | `/dashboard/day` | On filter change | Object with all sections (sales, income, transactions, appointments, distributionPayment, physicalSale, salesServices, salesProducts, appointmentRequestTime, hourWithMostTraffic, appointmentsByBookingMethod, appointmentsByTypeOFClient, bookingPreference, totalNetTeam, digitalChannels, campaignPerformance, conversionByChannel, newVsReturning, fovDistribution, healthScore, clientRiskAlerts, capacityHeatmap, discountsAndRefunds). |
| GET | `/dashboard/suggestions` | On mounting the AI tab (lazy) | Returns `suggestions[]` — rendered by `<SmartSuggestions />`. |

### Card distribution (`showCard`)

`Home.jsx:55-82` defines 5 `Set`s with the card IDs, and `showCard(cardId)` returns true if the ID belongs to the current tab:

- **business**: `kpiAverageTicket`, `kpiCancellationRate`, `kpiTipsRate`, `sales`, `income`, `transactions`, `discountsAndRefunds`, `distributionPayment`, `physicalSale`, `salesServices`, `salesProducts`, `appointments`, `appointmentRequestTime`, `hourWithMostTraffic`, `schedulingMethod`.
- **customers**: `kpiRetentionRate`, `kpiAvgIncomePerClient`, `kpiOnlineBookingRate`, `kpiWalkinRate`, `appointmentsByTypeOfClient`, `newVsReturning`, `fovDistribution`, `barberPreference`.
- **barbers**: `kpiTeamTotal`, `kpiTeamPreferenceRate`, `totalNetTeam`.
- **marketing**: `kpiOnlineBookingRateMkt`, `kpiBestChannel`, `digitalChannels`, `campaignPerformance`, `conversionByChannel`.
- **ai**: `healthScore`, `clientRiskAlerts`, `capacityHeatmap` (rendered in their own JSX block, not via `showCard`; plus `<SmartSuggestions />`).

### External dependencies
- `recharts` (BarChart, PieChart, Pie, Cell, ResponsiveContainer) — used in `hourWithMostTraffic`.
- `moment-timezone` — for `date` and timezone.
- `react-i18next` — labels and informational modals.

### Implementation notes
- The `Home.jsx` file mixes logic from all 5 tabs; ~1576 lines — a candidate for refactoring into per-tab sub-components.
- There is a large block of commented-out code (lines 433-509) corresponding to previous `useEffect` versions replaced by `useMemo`.
- The AI tab renders in a separate branch (`dashboardType === "ai"`) outside the standard grid.
- Cross-links: [[Business Tab]], [[Customers Tab]], [[Barbers Tab]], [[Marketing Tab]], [[AI Insights Tab]], [[Widgets]].
