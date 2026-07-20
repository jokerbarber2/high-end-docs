---
title: Dashboard — AI Insights Tab
tags: [barberlytics, frontend, dashboard, feature]
updated: 2026-07-20
type: feature
---
# Dashboard — AI Insights Tab

## Route

`/` (tab 4) — `<Home dashboardType="ai" />`.

## Functional

### Description
Metrics derived from AI / predictive analysis. Shows an overall business health score, at-risk customers (churn, at-risk, overdue), a capacity heatmap by day/hour, and a list of actionable smart suggestions.

### Flows
1. When the AI tab mounts, `sendRequest` is overridden to force a 3-month range (`period='custom'`, `date_from = today - 3 months`, `date_to = today`), with no barber filter.
2. `GET /dashboard/day` runs and, separately, `GET /dashboard/suggestions` (inside the lazy `<SmartSuggestions />` component).
3. The user sees 3 cards (health score, client risk alerts, capacity heatmap) + a smart suggestions section grouped by category.

**Alternative flows / edge cases**
- If `capacityHeatmap.cells` is empty, the `noAiData` message is shown.
- If `clientRiskAlerts.alerts` is empty, the same `noAiData` is shown.
- `SmartSuggestions` handles a loading spinner and an empty state with a green checkmark (`noSuggestions`).

### Roles with access
- **Owner** (1) — yes.
- **Admin** (2) — yes.
- **Manager** (3) — yes.
- **Receptionist** (4) — yes.
- **Barber** (5) — no.
- **Barber self-employed** (6) — no.

### Visible cards

- **healthScore** — SVG circle with progress `(health_score / 100)`. Below it, 4 mini-KPIs: `completion_rate`, `retention_rate`, `no_show_rate`, `avg_ticket`. Arc color: green >=70, yellow >=40, red <40.
- **clientRiskAlerts** — 3 summary chips (churn, at_risk, overdue counts) + a list of up to 10 alerts with the customer name, photo, `days_since_last`, `fov_cycle`, and a risk-level badge.
- **capacityHeatmap** — heatmap table 7 days x 13 hours (7am-19pm). Intensity based on `booking_count / max_count`. Per-cell tooltip with the count.

- **SmartSuggestions** (`Home.jsx:1392-1574`) — embedded lazy component:
  - Groups suggestions by section: `business` (capacity, revenue), `clients` (retention), `growth` (marketing).
  - Each suggestion has a `type` (critical, warning, info, success) and renders a card with an icon, category badge, severity badge (`!!!`, `!!`, `!`), title, description, and suggested action.
  - The `title_key`, `description_key`, `action_key` are remapped to local keys (`titleKeyMap`, `descKeyMap`, `actionKeyMap`) for translation via `resolveText(...)`.

---

## Technical

### Components
- `src/components/Migrar/screens/Dashboard/Home.jsx` — `dashboardType === "ai"` block (lines 720-883) + the `<SmartSuggestions />` subcomponent (lines 1392-1574).

### Endpoints consumed
| Verb | Route | When | Notes |
|-------|------|--------|-------|
| GET | `/dashboard/day` | On mounting the AI tab | Forced params: `period='custom'`, `date_from`, `date_to`, `barber_id: null`. |
| GET | `/dashboard/suggestions?timezone=&location_id=` | On mounting `<SmartSuggestions />` | Returns `data.suggestions[]`. |

### Expected structure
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

// suggestions endpoint:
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

### Implementation notes
- `<SmartSuggestions />` is defined inside the same `Home.jsx` file — it is not truly lazy (React.lazy); it just runs its own fetch on mount.
- The `titleKeyMap` / `descKeyMap` / `actionKeyMap` maps transform `suggestions.foo` → `dashboard.suggestionsFoo` (i18n namespace).
- Hardcoded CSS categories: `retention` (red), `capacity` (blue), `revenue` (yellow), `marketing` (light blue).
- Cross-links: [[Overview]], [[Marketing Tab]], [[Customers Tab]].
