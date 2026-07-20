# Dashboard — Customers Tab

## Ruta

`/` (tab 1) — `<Home dashboardType="customers" />`.

## Funcional

### Descripción
Vista centrada en el comportamiento de los clientes: retención, ingreso promedio por cliente, canal preferido de reserva, distribución por tipo de cliente y por frecuencia de visita (FOV), y preferencia por barbero.

### Flujos
Igual que [[Business Tab]]: filtros globales de `date`, `period`, `location`, `barber` reejecutan `/dashboard/day`.

### Roles con acceso
- Todos los perfiles (1-6). Barberos ven sólo su propia data (`barber_id` forzado).

### Cards visibles

**KPIs derivados (frontend)** — `Home.jsx:654-677`:
- **kpiRetentionRate** → `REPEAT / (NEW + REPEAT) * 100`.
- **kpiAvgIncomePerClient** → `total_income / total_bookings`.
- **kpiOnlineBookingRate** → `ONLINE / total_methods * 100`.
- **kpiWalkinRate** → `WALKIN / total_methods * 100`.

**Cards con data del backend**:
- **appointmentsByTypeOfClient** — DonutChart con 4 categorías desde `data.appointmentsByTypeOFClient[]` (nota: typo en `TypeOF` con F mayúscula):
  - NEW — `newClients`
  - RETENTION — `retentionClients`
  - REPEAT — `repeatClients`
  - RECOVERED — `recoveredClients`
- **newVsReturning** — StackedSegmentBar (`data.newVsReturning.groups[]`, entradas con `client_group: 'new'` o `'returning'`).
- **fovDistribution** — RankingBar con rangos de Frequency Of Visit (`data.fovDistribution.ranges[]`, keys: `weekly`, `biweekly`, `monthly`, `bimonthly`, `infrequent`).
- **barberPreference** — StackedSegmentBar mostrando `withPreference` vs `noPreference` (`data.bookingPreference[0]`).

---

## Técnico

### Componentes
- `src/components/Migrar/screens/Dashboard/Home.jsx` — cards renderizadas en la columna 3 (`col-4 w-colunm-dashboard`).

### Estructura de la respuesta esperada
```
data = {
  appointmentsByTypeOFClient: [{billdetail_customer_type: "NEW"|"RETENTION"|"REPEAT"|"RECOVERED"|"TOTAL", total_bookings, booking_percentage}],
  newVsReturning: {groups: [{client_group: "new"|"returning", total_clients, percentage}]},
  fovDistribution: {total, ranges: [{fov_range, total_clients, percentage}]},
  bookingPreference: [{preference, without_preference, percentage_appointmnet, percentage_appointmnet_without_preference}],
  appointmentsByBookingMethod: {appointment_methods: [{methods: "ONLINE"|"WALKIN"|"INTERNAL", total_bookings, percentage}]},
}
```

### Endpoints consumidos
| Verbo | Ruta | Cuándo |
|-------|------|--------|
| GET | `/dashboard/day` | Al cambiar filtros. Mismo endpoint que [[Business Tab]]. |

### Notas de implementación
- Los KPIs derivados calculan valores basados en la misma respuesta de `/dashboard/day` — no se hacen requests adicionales.
- La key `percentage_appointmnet` viene con typo desde backend (falta la `e`).
- Enlaces cruzados: [[Overview]], [[Widgets]], [[Business Tab]], [[Marketing Tab]].
