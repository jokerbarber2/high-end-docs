# Billing Details

## Ruta

`/settings/billing-details`

## Funcional

### Descripción
Pantalla de configuración de dirección de facturación, método de pago por defecto y consulta del historial de facturas emitidas por la suscripción a Barberlytics. También permite descargar cada factura en PDF.

### Flujos
1. Owner entra a `/settings/billing-details`.
2. `GET settings/billing-details` devuelve dirección, plan actual, método de pago por defecto y arreglo de transacciones.
3. Se muestran dos cards superiores:
   - "Billing address" — datos del negocio (name, address, city, state, zipcode). Botón "Edit details" abre `RightModal2` con `BodyBillingModal`.
   - "Default payment" — muestra la primer tarjeta (`CardPaymentMethod`) con botón "Edit" que navega a `/settings/manage-payment`.
4. Debajo, listado paginado (`DataTable` de `react-data-table-component`) con las facturas:
   - Columnas: tipo, total (dividido entre 100), fecha, acción (descargar PDF).
5. Descargar: `GET /settings/billing-details/download/:bill_reference` con `responseType: 'blob'` y auth headers manuales. Se genera un `<a download>` en memoria.

**Flujos alternativos / edge cases**
- Si no hay dirección definida muestra `billing.addressNotDefined`.
- Los filtros de tipo/mes/año están renderizados pero no aplican filtrado real al `DataTable` (solo setean `filterText`, no se conecta).

### Roles con acceso
- **Owner** (profile 1) — sí.
- **Admin** (profile 2) — sí.
- **Manager** (profile 3) — sí si el enlace está visible (según `SettingsScreen`).
- **Receptionist / Barbers** — no.

### Sub-funcionalidades / acciones
- Editar dirección de facturación (modal lateral).
- Navegar a Manage Payment Method.
- Descargar factura PDF por fila.

---

## Técnico

### Componentes
- `src/components/Migrar/screens/Settings/BillingDetailsAndInvoicesScreen.jsx` — pantalla.
- `src/components/atoms/RightModal/BodyBillingModal.jsx` — form de dirección (usa `HandlerCountriesStatesCities` para country/state/city).
- `src/components/atoms/Cards/CardMethodPay/CardPaymentMethod.jsx`.
- `src/components/atoms/RightModal/RightModal2.jsx`.
- `react-data-table-component` para la tabla.

### Estado y contextos
- `AppContext` — `app.token`, `app.profile`, `app.company`, `app.locationId` para los headers de descarga.
- Estado local: `data`, `isModalVisible`, `filters`, `filterText`, `resetPaginationToggle`.

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| GET   | `settings/billing-details` | On mount | Devuelve address, plan, cards, transactions. |
| GET   | `/settings/billing-details/download/:reference` | Al hacer click "Download" | `axios` directo (no `useFetch`) con `responseType: 'blob'`. |

### Dependencias externas
- `axios` (directo) — para descarga binaria.
- `react-data-table-component`.
- `moment-timezone` con locale por i18n.
- `HandlerCountriesStatesCities` (endpoint `general/get-states`, `general/get-cities`).

### Notas de implementación
- `bill_total / 100` — el backend guarda en centavos.
- Los headers de auth se envían manualmente porque `axios` directo no pasa por `useFetch`.
- Los filtros no funcionan (deuda técnica).
- Enlaces cruzados: [[Manage Payment Method]], [[Settings Root]], [[My Profile]].
