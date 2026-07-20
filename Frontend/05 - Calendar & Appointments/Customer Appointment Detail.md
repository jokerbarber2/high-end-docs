# Customer Appointment Detail

## Ruta

`/customer/appointments/:id/view/:appoinmentId` — detalle de una cita vista desde el perfil del cliente.

> Nota: la ruta usa `:appoinmentId` con typo (falta la `t`).

## Funcional

### Descripción
Vista read-only del detalle completo de una appointment específica de un cliente. Muestra los servicios que se realizaron (concept, valor, usuario que recibió el servicio, fecha, hora) y las transacciones asociadas (payment method, tipo, monto, fecha, estado). Al final se pinta un timeline (`AppointmentStatus`) con la línea de estados por la que pasó el appointment.

### Flujos
1. Se llega desde `Customer view` → tab de appointments → click en un card.
2. `sendRequest` → `GET customers/:appoinmentId/appointments/detail` (ojo: usa `appoinmentId` como bill/booking id, no como customer id).
3. Renderiza el detalle en secciones:
   - Lista de servicios (`bills_details.filter(x.service_id)`).
   - Lista de transacciones (`transactions[]`).
   - Timeline de estados (`AppointmentStatus states={data?.time_line}`).
4. Botón back (`fa-arrow-left`) → `nav(-1)`.

**Flujos alternativos / edge cases**
- Si el bill no tiene `service_id` en un item, se salta.
- Si no hay `transactions`, no se muestra la sección de "informationPay".
- El `TODO` comentado en línea 63 sugiere que en fase 2 se agregará un botón de refund.

### Roles con acceso
- Todos los perfiles autenticados con acceso al módulo de customers.

### Sub-funcionalidades / acciones
- Read-only. Sin acciones destructivas ni edición.

---

## Técnico

### Componentes
- `src/components/Migrar/screens/Customers/CustomerView/AppointmentDetailScreen.jsx` (133 líneas).
- `src/components/Migrar/componentes/ViewField.jsx` — labeled read-only field.
- `src/components/atoms/Buttons/ButtonLink.jsx`.
- `src/components/atoms/timeLine/AppointmentStatus.jsx` — timeline vertical con los estados.

### Estado y contextos
- `AppContext` — para `formatHour`.
- Estado local: `data`.
- Hooks: `useFetch`, `useTranslation`, `useNavigate`, `useParams`.

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| GET | `customers/:appoinmentId/appointments/detail` | On mount | El path usa `appoinmentId` (typo del route param). |

### Estructura esperada
```
data = {
  bills_details: [{ tx_id, service_id, billdetail_concept, service_price, customer_name, day, time }],
  transactions:  [{ tx_id, tx_payment_method, tx_type_transaction, tx_amount, tx_datetime, tx_status }],
  time_line:     [...]
}
```

### Notas de implementación
- Typo `appoinment` (falta t) tanto en el nombre del parámetro de la ruta (`Router.jsx`) como en el hook `useParams` — mantener consistencia si se refactoriza.
- El param `:id` de la ruta no se usa en el request (se usa `appoinmentId`); revisar si es correcto o si se debería pasar como header/otra ruta.
- El botón de refund está comentado desde una tarea futura ("2da fase").
- Enlaces cruzados: [[Calendar]], [[Checkout Appointment]].
