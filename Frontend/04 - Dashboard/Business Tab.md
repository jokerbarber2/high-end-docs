# Dashboard — Business Tab

## Ruta

`/` (tab 0) — `<Home dashboardType="business" />`.

## Funcional

### Descripción
Vista financiera y operativa del día seleccionado: ventas, ingresos, transacciones, distribución de pagos, ventas de servicios y productos, appointments completados/cancelados/no-show, horas pico y método de scheduling.

### Flujos
1. Usuario abre `/` — tab por defecto.
2. `FilterDashboard` permite ajustar `date`, `period` (day, week, month, custom), `location`, `barber`.
3. Cada cambio de filtro reejecuta `GET /dashboard/day`.
4. Los KPIs (`kpi*`) se calculan en frontend con los totales devueltos.

### Roles con acceso
- Todos los perfiles (1-6). Barberos ven sólo su propia data.

### Cards visibles

**KPIs derivados (frontend, sin backend)** — `Home.jsx:632-701`:
- **kpiAverageTicket** → `total_sales / total_transactions`.
- **kpiCancellationRate** → `(cancelled + no_show) / total_bookings * 100`.
- **kpiTipsRate** → `bill_tip_total / total_services * 100`.

**Cards con data del backend**:
- **sales** — DonutChart con porcentaje services vs products (`data.sales.percentage_services` / `percentage_products`), centro con `total_sales`.
- **income** — RankingBar con desglose: services, products, taxes, tips, fees, no-show (`data.income.*`).
- **transactions** — KpiCard con `data.transactions.total_transaction`.
- **discountsAndRefunds** — Dos KpiCards side-by-side: refunds y discounts (con % del total).
- **distributionPayment** — DonutChart con card, cash, giftcard, mixed, PAYMENT_LINK (`data.distributionPayment[0..4].total_bill`).
- **physicalSale** — StackedSegmentBar (products, giftcard) desde `data.physicalSale[]`.
- **salesServices** — RankingBar top 10 servicios más vendidos (`data.salesServices.services[]`).
- **salesProducts** — RankingBar top 10 productos más vendidos (`data.salesProducts.products[]`).
- **appointments** — DonutChart con completed, pendingCollection, cancelled, noShow (`data.appointments[0..3]`). NB: el orden asumido es `[0]=cancelled, [1]=completed, [2]=noShow, [3]=pendingCollection`.
- **appointmentRequestTime** — StackedSegmentBar morning/afternoon/evening (`data.appointmentRequestTime[0..2].total_for_slot`, con índice `[2]=morning`, `[0]=afternoon`, `[1]=evening`).
- **hourWithMostTraffic** — BarChart de recharts con `data.hourWithMostTraffic[]` (arr de `{time, appointments}`). Muestra la hora pico calculada en frontend.
- **schedulingMethod** — DonutChart internal / walkin / online (`data.appointmentsByBookingMethod.appointment_methods[]`).

---

## Técnico

### Componentes
- `src/components/Migrar/screens/Dashboard/Home.jsx` — implementación directa (líneas 886-1385).
- Widgets: [[Widgets]] — `KpiCard`, `DonutChart`, `RankingBar`, `StackedSegmentBar`.

### Endpoints consumidos
| Verbo | Ruta | Cuándo |
|-------|------|--------|
| GET | `/dashboard/day/params` | On mount. |
| GET | `/dashboard/day?date=YYYY-MM-DD&timezone=...&location_id=&barber_id=&period=day` | Al cambiar filtros. |

### Estructura de la respuesta esperada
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

### Notas de implementación
- El orden de índices para `appointments`, `distributionPayment` y `appointmentRequestTime` está hardcodeado — deuda técnica: cualquier cambio de orden en backend rompe el mapping.
- Cards con `null` o `undefined` se muestran vacías (los widgets tienen `emptyText` por defecto `t("dashboard.noDataYet")`).
- Enlaces cruzados: [[Overview]], [[Widgets]], [[Customers Tab]], [[Barbers Tab]].
