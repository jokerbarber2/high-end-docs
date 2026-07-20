# Online Booking

## Ruta

`/online-booking`

## Funcional

### Descripción
Configuración completa del booking online público de la sucursal: links compartibles (script embebible, link directo, front-desk link con UTM), disponibilidad, incremento de precio por ocupación, waitlist, métodos de pago aceptados y políticas de cancelación editables.

### Flujos
1. Owner o Admin entra a `/online-booking`.
2. `GET settings/online-booking/params` devuelve catálogos: `slots`, `interval`, `cancellation`, `time`, `payment_methods`.
3. `GET settings/online-booking` devuelve la configuración guardada.
4. La UI se divide en secciones (todas dentro de un solo `<form>` con `handleSubmit`):
   - **Booking Link** — snippets HTML del script embebible, script sin botón y botón standalone. Copyable con `navigator.clipboard`.
   - **Direct Booking Link** — link limpio + inputs UTM (`utmSource`, `utmMedium`, `utmCampaign`). Se calcula `bookingLinkWithUtm` reactivo.
   - **Front Desk Link** — link de recepción sin UTM.
   - **Booking Availability** — cuánto tiempo antes se puede reservar (`availability_minutes` + tipo), cuántos slots a futuro (`timeslots_future`), tamaño default de slot (`interval_slot`).
   - **Price Increase** — `surge_pricing_occupancy` (% ocupación que dispara) + `increase_value` con toggle `PERCENTAGE`/`FIXED`.
   - **Waiting List** — minutos para aceptar y minutos para llegar.
   - **Payment Methods** — activar/desactivar cada `payment_method` de la respuesta de params.
   - **Online Cancellation** — política: cuánto antes se puede cancelar, fee de late cancellation, máximo de cancelaciones permitidas.
   - **Scheduling & Cancellation policy** — HTML editable inline (`contentEditable` con `ref={policies}`); soporta tags `<<time_for_cancel>>`, `<<fee_cancellation>>`, `<<max_cancellations>>` que se sustituyen en runtime.
5. Guardar → `POST settings/online-booking` con todo el payload. Actualiza `app.timeSlot` y `localStorage.timeSlot`.

**Flujos alternativos / edge cases**
- La UI cambia según `app.profile`: `<= 3` ve todas las secciones; `>= 4` ve versión reducida (sin sección de políticas y UTM).
- Si `increaseType === "PERCENTAGE"` valida `max: 100`.
- Los snippets `company_script`, `company_button`, `company_script_without_button` los genera el backend.

### Roles con acceso
- **Owner / Admin / Manager** — vista completa (profile ≤ 3).
- **Receptionist** — vista reducida (profile ≥ 4).
- **Barbers** — no.

### Sub-funcionalidades / acciones
- Copiar links / snippets al portapapeles.
- Editar políticas HTML inline.
- Toggle métodos de pago.
- Ajustar surge pricing.

---

## Técnico

### Componentes
- `src/components/Migrar/screens/Settings/OnlineBookingScreen.jsx` — pantalla monolítica (~1200 líneas).
- `src/components/Migrar/componentes/cards/CardPaymentMethod/CardPaymentMethod` — card con toggle por método.
- `src/components/atoms/Buttons/ButtonToggle/ButtonToggle` — toggle porcentaje/dólar.
- `CardBlueMessages` — cards informativos.
- `ViewField` — mostrar strings con borde (los links).

### Estado y contextos
- `AppContext` — `app.locationId`, `app.profile`, `setApp` para persistir `timeSlot`.
- `useForm` (react-hook-form) con `watch` para inputs reactivos (`increaseType`, `timeCancellation`, `feeCancellation`, `maxCancellation`).
- Estado local: `time`, `slots`, `paymentMethods`, `timeSlotInterval`, `cancellation`, `selectedPaymentMethods`, `utmSource`, `utmMedium`, `utmCampaign`, `form`.
- `useRef` para el editor de políticas HTML.

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| GET   | `settings/online-booking/params` | On mount y al cambiar `locationId` / `profile` | Devuelve catálogos. |
| GET   | `settings/online-booking` | Después de params | Config guardada. |
| POST  | `settings/online-booking` | Al guardar | Envía todo excepto `company_script`, `company_booking_link`, `company_frontdesk_link`, `company_button`. |

### Dependencias externas
- `react-hook-form`, `react-i18next`, MUI `Divider`.
- `navigator.clipboard` para copy-paste.

### Notas de implementación
- El código tiene mucha duplicación entre la rama `app.profile <= 3` y `app.profile >= 4` (deuda técnica clara para refactorizar).
- El editor de políticas es `contentEditable` en un `<pre>` con `dangerouslySetInnerHTML`; los tags se reemplazan en runtime en una tabla debajo.
- Enlaces cruzados: [[Settings Root]], [[Channels]], [[Sales Taxes]], [[Payment Integration]].
