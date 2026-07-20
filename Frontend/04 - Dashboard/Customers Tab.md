---
title: Dashboard — Customers Tab
tags: [barberlytics, frontend, dashboard, feature]
updated: 2026-07-20
type: feature
---
# Dashboard — Customers Tab

## Route

`/` (tab 1) — `<Home dashboardType="customers" />`.

## Functional

### Description
View focused on customer behavior: retention, average income per customer, preferred booking channel, distribution by customer type and by frequency of visit (FOV), and barber preference.

### Flows
Same as [[Business Tab]]: the global `date`, `period`, `location`, `barber` filters re-run `/dashboard/day`.

### Roles with access
- All profiles (1-6). Barbers only see their own data (`barber_id` forced).

### Visible cards

**Derived KPIs (frontend)** — `Home.jsx:654-677`:
- **kpiRetentionRate** → `REPEAT / (NEW + REPEAT) * 100`.
- **kpiAvgIncomePerClient** → `total_income / total_bookings`.
- **kpiOnlineBookingRate** → `ONLINE / total_methods * 100`.
- **kpiWalkinRate** → `WALKIN / total_methods * 100`.

**Cards with backend data**:
- **appointmentsByTypeOfClient** — DonutChart with 4 categories from `data.appointmentsByTypeOFClient[]` (note: typo in `TypeOF` with capital F):
  - NEW — `newClients`
  - RETENTION — `retentionClients`
  - REPEAT — `repeatClients`
  - RECOVERED — `recoveredClients`
- **newVsReturning** — StackedSegmentBar (`data.newVsReturning.groups[]`, entries with `client_group: 'new'` or `'returning'`).
- **fovDistribution** — RankingBar with Frequency Of Visit ranges (`data.fovDistribution.ranges[]`, keys: `weekly`, `biweekly`, `monthly`, `bimonthly`, `infrequent`).
- **barberPreference** — StackedSegmentBar showing `withPreference` vs `noPreference` (`data.bookingPreference[0]`).

---

## Technical

### Components
- `src/components/Migrar/screens/Dashboard/Home.jsx` — cards rendered in column 3 (`col-4 w-colunm-dashboard`).

### Expected response structure
```
data = {
  appointmentsByTypeOFClient: [{billdetail_customer_type: "NEW"|"RETENTION"|"REPEAT"|"RECOVERED"|"TOTAL", total_bookings, booking_percentage}],
  newVsReturning: {groups: [{client_group: "new"|"returning", total_clients, percentage}]},
  fovDistribution: {total, ranges: [{fov_range, total_clients, percentage}]},
  bookingPreference: [{preference, without_preference, percentage_appointmnet, percentage_appointmnet_without_preference}],
  appointmentsByBookingMethod: {appointment_methods: [{methods: "ONLINE"|"WALKIN"|"INTERNAL", total_bookings, percentage}]},
}
```

### Endpoints consumed
| Verb | Route | When |
|-------|------|--------|
| GET | `/dashboard/day` | On filter change. Same endpoint as [[Business Tab]]. |

### Implementation notes
- The derived KPIs compute values from the same `/dashboard/day` response — no additional requests are made.
- The `percentage_appointmnet` key comes with a typo from the backend (missing the `e`).
- Cross-links: [[Overview]], [[Widgets]], [[Business Tab]], [[Marketing Tab]].
