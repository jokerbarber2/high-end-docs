---
title: Dashboard — Widgets Preview
tags: [barberlytics, frontend, dashboard, feature]
updated: 2026-07-20
type: feature
---
# Dashboard — Widgets Preview

## Route

`/dashboard/widgets-preview` — hidden route, not linked in the UI (does not appear in the sidebar). Accessed by typing the URL manually.

## Functional

### Description
Preview / visual validation screen for the 4 dashboard widgets ([[Widgets]]). Renders each one with fake data across multiple variants (loading, empty, with success/warning/danger tone, etc.) in both light and dark mode. Used to validate the design before applying it to the real dashboard.

### Flows
1. The user navigates to `/dashboard/widgets-preview`.
2. They see the 4 sections: KpiCard, DonutChart, RankingBar, StackedSegmentBar — each with several examples.

### Roles with access
- All authenticated profiles. The route is inside the authenticated layout (`<App />`) but has no additional checks.

### Sub-features / actions
- No interactivity — a purely visual screen.

---

## Technical

### Components
- `src/components/Migrar/screens/Dashboard/widgets/DashboardWidgetsPreview.jsx` — instantiates each widget with multiple data fixtures.
- `src/components/Migrar/screens/Dashboard/widgets/DashboardWidgetsPreview.css` — preview layout styles.

### State & contexts
- None.

### Endpoints consumed
- None.

### External dependencies
- The same widgets: [[Widgets]].

### Implementation notes
- It is a dev utility, not a final product. Author: Carlos Mendez.
- Could be considered for moving to Storybook or similar in the future.
- The route is declared in `src/router/Router.jsx:310`.
- Cross-links: [[Widgets]].
