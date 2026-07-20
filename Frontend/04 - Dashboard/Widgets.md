---
title: Dashboard — Widgets
tags: [barberlytics, frontend, dashboard, feature]
updated: 2026-07-20
type: feature
---
# Dashboard — Widgets

## Route

`internal` — components reused across the entire dashboard section.

## Functional

### Description
A set of 4 visual widgets that replace/standardize the pie charts and lists of the dashboard. All support `loading` and `empty` states consistently, translate automatically, and use the design system's CSS variables (`--light-*`).

The widgets are consumed from [[Business Tab]], [[Customers Tab]], [[Barbers Tab]], [[Marketing Tab]], and [[AI Insights Tab]] (indirectly).

### Sub-features / actions
- Each widget can render with `loading={true}` to show a skeleton.
- Each widget shows an empty state when there is no data (`emptyText` configurable, default `t("dashboard.noDataYet")`).

---

## Technical

### Components

#### `KpiCard`
`src/components/Migrar/screens/Dashboard/widgets/KpiCard/KpiCard.jsx`

Simple card with a large numeric value, title, and optional sub-label.

**Props**:
- `title: string` — the KPI label.
- `value: string | number` — main value.
- `subLabel?: string` — secondary text below the value.
- `icon?: string` — fontawesome regular icon (e.g. `"fa-dollar-sign"`).
- `tone?: "default" | "success" | "warning" | "danger"` — accent color.
- `loading?: boolean` — shows a skeleton.
- `emptyText?: string` — text when `value` is null/undefined (default `"—"`).

**When to use**: showing a single number or short text (average ticket, retention rate, total transactions, best channel).

#### `DonutChart`
`src/components/Migrar/screens/Dashboard/widgets/DonutChart/DonutChart.jsx`

recharts donut with the total in the center and a side legend with values.

**Props**:
- `title: string`
- `data: [{name, value, color}]`
- `centerValue?: string | number` — default: sum of the values.
- `centerLabel?: string`
- `formatValue?: (v:number) => string`
- `loading?, emptyText?`

**When to use**: pie charts with 3+ categories where the total matters (sales, appointments, distributionPayment, schedulingMethod, appointmentsByTypeOfClient).

**Detail**: `getCenterFontSize()` scales the center font-size between 22px and 11px based on the string length, to avoid overflow in the donut hole.

#### `RankingBar`
`src/components/Migrar/screens/Dashboard/widgets/RankingBar/RankingBar.jsx`

Ordered list with horizontal bars proportional to the set maximum and an inline value at the end. Pure CSS, no recharts.

**Props**:
- `title: string`
- `items: [{name, value, color?, id?}]`
- `accentColor?: string` — default color if the item has no color.
- `formatValue?: (v) => string`
- `limit?: number` — top N.
- `loading?, emptyText?, emptyIcon?`

**When to use**: long categorical rankings and breakdowns (income, totalNetTeam, salesServices, salesProducts, digitalChannels, campaignPerformance, conversionByChannel, fovDistribution).

#### `StackedSegmentBar`
`src/components/Migrar/screens/Dashboard/widgets/StackedSegmentBar/StackedSegmentBar.jsx`

A single horizontal bar split into 2-4 proportional segments with labels below.

**Props**:
- `title: string`
- `data: [{name, value, color}]`
- `formatValue?: (v) => string`
- `showPercent?: boolean` — default true.
- `loading?, emptyText?`

**When to use**: pie charts with few categories (2-4), such as `physicalSale`, `appointmentRequestTime`, `barberPreference`, `newVsReturning`.

### State & contexts
- None. All widgets are pure presentational components.
- They consume `useTranslation` only for the fallback text (`noDataYet`).

### Endpoints consumed
- None. The data arrives already processed from the parent.

### External dependencies
- `recharts` (`DonutChart` only).
- `react-i18next` (empty text).

### Implementation notes
- All written with full JSDoc by `@author Carlos Mendez`.
- The CSS files live next to each component (`KpiCard.css`, `DonutChart.css`, etc.).
- `KpiCard` tones use the `dash-kpi-{tone}` class to color the value.
- Cross-links: [[Widgets Preview]] (hidden route for validation), [[Business Tab]], [[Customers Tab]], [[Barbers Tab]], [[Marketing Tab]].
