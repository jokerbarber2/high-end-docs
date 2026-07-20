# POS & Payroll

Gestión de puntos de venta, transacciones, nómina y comisiones del equipo.

## Contenido

- [[Sales Tips]] — configuración de porcentajes/montos de propina.
- [[Payroll]] — reporte y descarga de nómina por tipo (Commission, Rent, Salary).
- [[Transactions]] — listado y detalle de transacciones brutas del negocio.
- [[Team Commission]] — configuración de reglas de deducción de comisión.

## Rutas

| Ruta | Componente |
|------|-----------|
| `/sales-tips` | `TipsScreen` |
| `/payroll` | `PayrollTabs` |
| `/transactions` | `Transactions` |
| `/transactions/view/:id` | `TransactionsView` |
| `/team-commission` | `CommissionsScreen` |

## Endpoints principales

| Verbo | Ruta | Uso |
|-------|------|-----|
| GET / POST / PUT | `settings/tips` | Tips config (get, create, default). |
| GET | `payroll?type=COMMISSION|RENT|SALARY&locationId=&startDate=&endDate=` | Data de nómina. |
| GET | `payroll/export?mode=csv|excel|pdf&locationId=&startDate=&endDate=` | Descarga. |
| GET | `transactions` | Listado. |
| GET / PUT | `transactions/:id` | Detalle, update status. |
| GET / POST | `commissions` | Config de reglas de comisión. |
