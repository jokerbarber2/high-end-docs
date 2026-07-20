---
title: Customer Appointment Detail
tags: [barberlytics, frontend, calendar-appointments, feature]
updated: 2026-07-20
type: feature
---
# Customer Appointment Detail

## Route

`/customer/appointments/:id/view/:appoinmentId` — detail of an appointment viewed from the customer profile.

> Note: the route uses `:appoinmentId` with a typo (missing the `t`).

## Functional

### Description
Read-only view of the full detail of a specific customer appointment. Shows the services that were performed (concept, value, user who received the service, date, time) and the associated transactions (payment method, type, amount, date, status). At the bottom, a timeline (`AppointmentStatus`) is rendered showing the status line the appointment went through.

### Flows
1. Reached from `Customer view` → appointments tab → click on a card.
2. `sendRequest` → `GET customers/:appoinmentId/appointments/detail` (note: uses `appoinmentId` as the bill/booking id, not as the customer id).
3. Renders the detail in sections:
   - Services list (`bills_details.filter(x.service_id)`).
   - Transactions list (`transactions[]`).
   - Status timeline (`AppointmentStatus states={data?.time_line}`).
4. Back button (`fa-arrow-left`) → `nav(-1)`.

**Alternative flows / edge cases**
- If the bill has no `service_id` in an item, it is skipped.
- If there are no `transactions`, the "informationPay" section is not shown.
- The `TODO` comment on line 63 suggests a refund button will be added in phase 2.

### Roles with access
- All authenticated profiles with access to the customers module.

### Sub-features / actions
- Read-only. No destructive actions or editing.

---

## Technical

### Components
- `src/components/Migrar/screens/Customers/CustomerView/AppointmentDetailScreen.jsx` (133 lines).
- `src/components/Migrar/componentes/ViewField.jsx` — labeled read-only field.
- `src/components/atoms/Buttons/ButtonLink.jsx`.
- `src/components/atoms/timeLine/AppointmentStatus.jsx` — vertical timeline with the statuses.

### State & contexts
- `AppContext` — for `formatHour`.
- Local state: `data`.
- Hooks: `useFetch`, `useTranslation`, `useNavigate`, `useParams`.

### Endpoints consumed
| Verb | Route | When | Notes |
|-------|------|--------|-------|
| GET | `customers/:appoinmentId/appointments/detail` | On mount | The path uses `appoinmentId` (route param typo). |

### Expected structure
```
data = {
  bills_details: [{ tx_id, service_id, billdetail_concept, service_price, customer_name, day, time }],
  transactions:  [{ tx_id, tx_payment_method, tx_type_transaction, tx_amount, tx_datetime, tx_status }],
  time_line:     [...]
}
```

### Implementation notes
- The `appoinment` typo (missing t) exists both in the route parameter name (`Router.jsx`) and in the `useParams` hook — keep consistency if refactored.
- The route's `:id` param is not used in the request (`appoinmentId` is used instead); check whether this is correct or whether it should be passed as a header/another route.
- The refund button is commented out as a future task ("2nd phase").
- Cross-links: [[Calendar]], [[Checkout Appointment]].
