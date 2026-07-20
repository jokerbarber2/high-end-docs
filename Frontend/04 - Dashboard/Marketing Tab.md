---
title: Dashboard — Marketing Tab
tags: [barberlytics, frontend, dashboard, feature]
updated: 2026-07-20
type: feature
---
# Dashboard — Marketing Tab

## Route

`/` (tab 3) — `<Home dashboardType="marketing" />`.

## Functional

### Description
Channel and campaign analytics. Measures online bookings, best channel by conversion, digital channels that bring traffic, campaign performance, and per-channel conversion ranking.

### Flows
Same as [[Business Tab]] — global filters.

### Roles with access
- **Owner** (1) — yes.
- **Admin** (2) — yes.
- **Manager** (3) — yes.
- **Receptionist** (4) — yes.
- **Barber** (5) — no (tab hidden by `DashboardTabs.jsx:39`).
- **Barber self-employed** (6) — no.

### Visible cards

**Derived KPIs (frontend)** — `Home.jsx:668-700`:
- **kpiOnlineBookingRateMkt** — same value as `kpiOnlineBookingRate` (Customers), replicated here to have a KPI in the tab header.
- **kpiBestChannel** — channel with the highest `conversion_rate`. Shows the channel name + formatted rate (`X.X%`).

**Cards with backend data**:
- **digitalChannels** — RankingBar of online bookings per channel (`data.digitalChannels.channels[]` with `{channel, total_bookings, percentage}`). Total in the title (`data.digitalChannels.total`).
- **campaignPerformance** — RankingBar per campaign (`data.campaignPerformance.campaigns[]` with `{campaign, total_bookings, percentage}`). Campaigns with `'no_campaign'` are translated as `noCampaign`.
- **conversionByChannel** — RankingBar showing `conversion_rate` (%) per channel (`data.conversionByChannel.channels[]` with `{channel, conversion_rate}`). NB: `Home.jsx:689` accesses `conversionByChannel` as an array, but later `Home.jsx:607` accesses it as `.channels`. Verify backend consistency.

---

## Technical

### Components
- `src/components/Migrar/screens/Dashboard/Home.jsx` — cards rendered in the third column.

### Endpoints consumed
| Verb | Route | When |
|-------|------|--------|
| GET | `/dashboard/day` | On filter change. Same endpoint as [[Business Tab]]. |

### Expected structure
```
data = {
  digitalChannels:      { total, channels:  [{channel, total_bookings, percentage}] },
  campaignPerformance:  { total, campaigns: [{campaign, total_bookings, percentage}] },
  conversionByChannel:  { channels: [{channel, conversion_rate}] } // or root array
}
```

### Implementation notes
- There is an inconsistency in how `conversionByChannel` is accessed: to compute `kpiBestChannel` a `reduce` runs over the root array (`Home.jsx:690`), but to render the RankingBar it reads `.channels` (`Home.jsx:607, 1290`). One of the two accesses is buggy.
- The `empty state` of each card shows `t("dashboard.noMarketingData")`.
- Cross-links: [[Overview]], [[Widgets]], [[Customers Tab]], [[AI Insights Tab]].
