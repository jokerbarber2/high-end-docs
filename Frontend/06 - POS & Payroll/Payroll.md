# Payroll

## Ruta

`/payroll` — nómina y reporte de pagos al equipo.

## Funcional

### Descripción
Reporte de nómina del equipo dividido en 3 tabs según el modelo de pago del barbero: Commission (por comisión sobre ventas), Rent (por alquiler/silla), Salary (salario fijo). Cada tab lista los barberos con sus totales por período (semanal / quincenal / mensual / custom) y permite descargar en CSV, Excel o PDF.

### Flujos
1. Al montar `PayrollTabs`, se construyen 3 tabs con `PayrollCommissionScreen`, `PayrollRentScreen`, `PayrollSalaryScreen`.
2. Cada screen ejecuta:
   - `sendRequest` → `GET payroll?type={COMMISSION|RENT|SALARY}` (sin fechas, backend devuelve el período por defecto).
   - Setea `periodRange` (`WEEKLY | BIWEEKLY | MONTHLY | CUSTOM`) y `startDayOfPeriod` desde la respuesta.
   - `getRangeDate` calcula el rango de fechas basado en el `periodRange` y `startDayOfPeriod`.
3. El usuario puede filtrar por location y por rango de fechas custom.
4. Al cambiar filtros → `sendRequestWithFilters` con `startDate`/`endDate` explícitos.
5. Descarga → `downloadReport(mode)` → `GET payroll/export?mode=...` con headers manuales (Authorization, Profile, Company, Location, Timezone).

**Flujos alternativos / edge cases**
- Ver `TODO.md` en la carpeta: la pantalla necesita ajustes de API para las opciones de descarga (ticket BAR-908, 2025-08-04, Vicente Bolivar).
- `PayrollSalaryScreen` — verifica con `null && undefined` en un condicional (línea 76-79) que probablemente no es lo que se buscaba.
- El header `HeaderScreen` de `PayrollTabs` recibe `actions={exportActions}` — se setea desde cada sub-screen vía `setExportActions` para que la barra superior tenga los botones de descarga contextualizados al tab activo.

### Roles con acceso
- No hay checks explícitos de perfil en los componentes. Depende del acceso al item en el sidebar (backend controla via permissions).

### Sub-funcionalidades / acciones
- Cambiar de tab (Commission / Rent / Salary).
- Filtrar por location.
- Cambiar rango de fechas.
- Descargar CSV / Excel / PDF.
- Seleccionar rows para (posiblemente) descargar sólo esos — hay `selectedRows` state pero no se ve el consumo en el código truncado.

---

## Técnico

### Componentes
- `src/components/pages/Payroll/PayrollTabs.jsx` (48 líneas) — orquestador. Setea `actions` con los 3 tabs.
- `src/components/pages/Payroll/PayrollCommissionScreen.jsx` (515 líneas).
- `src/components/pages/Payroll/PayrollRentScreen.jsx` (510 líneas).
- `src/components/pages/Payroll/PayrollSalaryScreen.jsx` (490 líneas).
- `src/components/pages/Payroll/DateRangePicker.jsx` (55 líneas) — date range picker específico.
- `src/components/Migrar/componentes/Inputs/InputRangeDate/InputRangeDate.jsx` — input compartido.
- `src/components/Migrar/componentes/Inputs/InputSelect/InputSelectNoValidated.jsx` — select de location.

### Columnas de la tabla (Commission)
- Member (`fullname` + `user_photo`).
- Services (`services_sold`).
- Services Sales, Products Sales.
- Services Commissions, Products Commissions.
- Total Commission (calculado en frontend: `service_commission + product_commission`).
- Taxes, Tips, Net Pay (`payment`).

### Estado y contextos
- `AppContext` — `timezone`, `locations`, `profile`.
- Estado local: `data`, `filteredData`, `startDate`, `endDate`, `changedDates`, `locations`, `selectLocationId`, `resetPaginationToggle`, `initCharge`, `periodRange`, `startDayOfPeriod`, `rangeDates`, `selectedRows`, `resetInputDates`, `dayOfPeriod`, `customDates`.

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| GET | `payroll?locationId=&startDate=null&endDate=null&type=COMMISSION|RENT|SALARY` | On mount por tab | Devuelve `data[]`, `range`, `startDate`, y en cada row `days_for_range`. |
| GET | `payroll?locationId=&startDate=&endDate=&type=...` | Al cambiar filtros | Fetch con fechas. |
| GET | `${env.urlBackend}/payroll/export?mode=csv|excel|pdf&locationId=&startDate=&endDate=` | Descarga | Usa `fetch` nativo (no `useFecth`) con headers Auth, Profile, Company, Location, Timezone leídos de `localStorage`. |

### Dependencias externas
- `moment-timezone`.
- `react-data-table-component`.
- `react-i18next`.
- `env-local` (para `env.urlBackend`).

### Notas de implementación
- Los 3 sub-screens son casi idénticos: mismo layout, mismo estado, misma lógica de fechas — sólo cambia el `type` y las columnas. Deuda técnica clara: extraer un hook `usePayroll(type)` y un componente base.
- Autenticación en descarga: los headers se leen manualmente de `localStorage` en vez de usar el interceptor del `useFecth` hook — cualquier cambio en el mecanismo de auth requiere tocar 3 lugares.
- `TODO.md` (Vicente Bolivar, 2025-08-04, BAR-908): validar 100% funcionalidad de descargas PDF/CSV/Excel una vez arregle backend.
- Enlaces cruzados: [[Team Commission]], [[Transactions]].
