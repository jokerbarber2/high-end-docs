---
title: Dashboard — Barbers Tab
tags: [barberlytics, frontend, dashboard, feature]
updated: 2026-07-20
type: feature
---
# Dashboard — Barbers Tab

## Route

`/` (tab 2) — `<Home dashboardType="barbers" />`.

## Functional

### Description
Team ranking: net total for the day and per-barber sales detail, plus a barber-loyalty KPI.

### Flows
Same as [[Business Tab]]: the global filters re-run `/dashboard/day`. For barber profiles (5 and 6), only their own data is shown.

### Roles with access
- All profiles (1-6). For barbers, `barber_id` is fixed to the authenticated `userId`, so they only see their own row.

### Visible cards

**Derived KPIs (frontend)** — `Home.jsx:679-686`:
- **kpiTeamTotal** — aggregated net total (`data.totalNetTeam.total_day`), shown as currency in a KpiCard.
- **kpiTeamPreferenceRate** — `preference / (preference + without_preference) * 100`. Reflects the % of appointments that were with a preferred barber.

**Cards with backend data**:
- **totalNetTeam** — RankingBar with the list of barbers ordered by the day's sales. Source: `data.totalNetTeam.barbers[]` with `{user_id, barber_name, barber_level, photo, sales: {total, percentage_of_day}}`.

---

## Technical

### Components
- `src/components/Migrar/screens/Dashboard/Home.jsx` — cards rendered in the first column.

### Expected response structure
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

### Endpoints consumed
| Verb | Route | When |
|-------|------|--------|
| GET | `/dashboard/day` | On filter change. |

### Implementation notes
- If `barber_level === "No level"`, the translation key `levelComponent.noLevel` is shown.
- Cross-links: [[Overview]], [[Widgets]], [[Business Tab]].
