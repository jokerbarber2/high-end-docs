---
title: Dashboard
tags: [barberlytics, frontend, dashboard, index]
updated: 2026-07-20
type: index
---
# Dashboard

Business metrics, KPIs, and analytics. Default entry point of the application (`/`).

## Index

- [[Overview]] — how `DashboardTabs` orchestrates the 5 tabs.
- [[Business Tab]] — KPIs and cards of the Business tab (sales, income, transactions, appointments, etc.).
- [[Customers Tab]] — retention, customer type, barber preference, FOV.
- [[Barbers Tab]] — team totals and per-barber ranking.
- [[Marketing Tab]] — channels, campaigns, conversion, new vs returning.
- [[AI Insights Tab]] — health score, risk alerts, capacity heatmap, smart suggestions.
- [[Widgets]] — inventory of reusable widgets (KpiCard, DonutChart, RankingBar, StackedSegmentBar).
- [[Widgets Preview]] — hidden preview route for visual validation.

## Main endpoints

| Verb | Route | Usage |
|-------|------|-----|
| GET | `/dashboard/day/params` | Initial filters (locations, barbers). |
| GET | `/dashboard/day` | Full dashboard data based on filters. |
| GET | `/dashboard/suggestions` | Smart suggestions (AI tab only). |

## Roles with access

- All 5 tabs are visible to Owner / Admin / Manager / Receptionist (profiles 1-4).
- Barber / Barber self-employed (profiles 5-6) only see Business, Customers, and Barbers. The `barber_id` is forced to the authenticated `userId`.
