---
title: Dashboard — Business Tab
tags: [barberlytics, frontend, dashboard, feature]
updated: 2026-07-20
type: feature
---
# Dashboard — Business Tab

## Route

`/` (tab 0) — `<Home dashboardType="business" />`.

## Functional

### Description
Financial and operational view of the selected day: sales, income, transactions, payment distribution, service and product sales, completed/cancelled/no-show appointments, peak hours, and scheduling method.

### Flows
1. User opens `/` — default tab.
2. `FilterDashboard` lets the user adjust `date`, `period` (day, week, month, custom), `location`, `barber`.
3. Each filter change re-runs `GET /dashboard/day`.
4. The KPIs (`kpi*`) are computed on the frontend from the returned totals.

### Roles with access
- All profiles (1-6). Barbers only see their own data.

### Visible cards

**Derived KPIs (frontend, no backend)** — `Home.jsx:632-701`:
- **kpiAverageTicket** → `total_sales / total_transactions`.
- **kpiCancellationRate** → `(cancelled + no_show) / total_bookings * 100`.
- **kpiTipsRate** → `bill_tip_total / total_services * 100`.

**Cards with backend data**:
- **sales** — DonutChart with services vs products percentage (`data.sales.percentage_services` / `percentage_products`), center showing `total_sales`.
- **income** — RankingBar with breakdown: services, products, taxes, tips, fees, no-show (`data.income.*`).
- **transactions** — KpiCard with `data.transactions.total_transaction`.
- **discountsAndRefunds** — Two KpiCards side-by-side: refunds and discounts (with % of total).
- **distributionPayment** — DonutChart with card, cash, giftcard, mixed, PAYMENT_LINK (`data.distributionPayment[0..4].total_bill`).
- **physicalSale** — StackedSegmentBar (products, giftcard) from `data.physicalSale[]`.
- **salesServices** — RankingBar top 10 best-selling services (`data.salesServices.services[]`).
- **salesProducts** — RankingBar top 10 best-selling products (`data.salesProducts.products[]`).
- **appointments** — DonutChart with completed, pendingCollection, cancelled, noShow (`data.appointments[0..3]`). NB: the assumed order is `[0]=cancelled, [1]=completed, [2]=noShow, [3]=pendingCollection`.
- **appointmentRequestTime** — StackedSegmentBar morning/afternoon/evening (`data.appointmentRequestTime[0..2].total_for_slot`, with index `[2]=morning`, `[0]=afternoon`, `[1]=evening`).
- **hourWithMostTraffic** — recharts BarChart with `data.hourWithMostTraffic[]` (array of `{time, appointments}`). Shows the peak hour computed on the frontend.
- **schedulingMethod** — DonutChart internal / walkin / online (`data.appointmentsByBookingMethod.appointment_methods[]`).

---

## Technical

### Components
- `src/components/Migrar/screens/Dashboard/Home.jsx` — direct implementation (lines 886-1385).
- Widgets: [[Widgets]] — `KpiCard`, `DonutChart`, `RankingBar`, `StackedSegmentBar`.

### Endpoints consumed
| Verb | Route | When |
|-------|------|--------|
| GET | `/dashboard/day/params` | On mount. |
| GET | `/dashboard/day?date=YYYY-MM-DD&timezone=...&location_id=&barber_id=&period=day` | On filter change. |

### Expected response structure
```
data = {
  sales: {total_sales, percentage_services, percentage_products, ...},
  income: {total_sales, total_services, total_products, taxes, bill_tip_total, bill_fee_total, total_not_present, percentage_*},
  transactions: {total_transaction},
  appointments: [{bookings, booking_percentage} x4],
  distributionPayment: [{total_bill, percentage} x5],
  physicalSale: [{physical_sales, total}],
  salesServices: {total, services: [{service_id, service_name, service_image, quantity, percentage}]},
  salesProducts: {total, products: [{product_id, product_name, product_image, quantity, percentage}]},
  appointmentRequestTime: [{total_for_slot} x3],
  hourWithMostTraffic: [{time, appointments}],
  appointmentsByBookingMethod: {appointment_methods: [{methods, total_bookings, percentage}]},
  discountsAndRefunds: {refund, percentage_refund, discount, percentage_discount},
}
```

### Implementation notes
- The index order for `appointments`, `distributionPayment`, and `appointmentRequestTime` is hardcoded — technical debt: any order change on the backend breaks the mapping.
- Cards with `null` or `undefined` render empty (the widgets have `emptyText` defaulting to `t("dashboard.noDataYet")`).
- Cross-links: [[Overview]], [[Widgets]], [[Customers Tab]], [[Barbers Tab]].
