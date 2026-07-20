---
title: Núcleo Compartido — BookingFlow
tags: [barberlytics, booking-flow, motor, nucleo]
updated: 2026-07-18
---

# Núcleo Compartido — `BookingFlow`

[[Booking Flow (Índice)|← Índice]] · [[00 - Arquitectura General]]

`BookingFlow` (`src/components/booking-flow.tsx`, ~1970 líneas) es el **motor de reserva** que consumen las 4 superficies: [[Widget — Funcional|widget]], [[Directo — Funcional|link directo]], [[Front Desk — Funcional|kiosco]] y el sitio demo. Cada superficie sólo cambia el **contenedor** y las **props**.

## 1. Firma y props

```ts
BookingFlow({ onClose, initialPhone, onBooked, configOverride, utmParams })
```
| Prop | Tipo | Uso |
|---|---|---|
| `onClose` | `() => void` | Botón X. Sin él, no se muestra la X. |
| `initialPhone` | `string` | Pre-rellena teléfono y **auto-salta** el paso phone (kiosco). |
| `onBooked` | `(bookedDates: string[]) => void` | Callback tras confirmar (kiosco recarga citas). |
| `configOverride` | `Config` | Fuerza `uuid`/`profile` (link directo, kiosco). |
| `utmParams` | `UtmParams` | Origen de la reserva. |

## 2. Máquina de estados (`step`)

```ts
type Step = "phone" | "profile" | "welcome" | "location" | "service"
          | "barber-detail" | "datetime" | "confirm" | "payment" | "done";
```

```
phone ──► (nuevo) ──► profile ──┐
   │                             ▼
   └──► (con historial) ──► welcome ──► confirm ──► payment* ──► done
                              │
   (nuevo / "choose different")──► location* ──► service ⇄ barber-detail ──► datetime ──► confirm
```
`*` condicional: `location` sólo si >1 sede; `payment` sólo si hay métodos de pago online.

### Pasos
1. **phone** — teléfono + selector de país; tarjeta del negocio (logo, "Open today", teléfono). Auto-salta con `initialPhone`.
2. **profile** — registro de cliente nuevo ("Let's get to know you": First/Last name, Email; teléfono solo-lectura). `createCustomer`.
3. **welcome** ("Welcome back") — cliente con historial; preselecciona última visita + picker inline de fecha/hora (§5).
4. **location** — selección de sede (sólo si varias). Auto-salta si una.
5. **service** — pestañas *Services* / *Barbers*; servicios por categoría; multi-servicio si `MULTI_SERVICE_ENABLED`; estados carga/vacío.
6. **barber-detail** — perfil del barbero (galería, servicios, testimonios) + "Select this barber".
7. **datetime** — calendario 14 días + slots por franja (`TimeGroups`); si sin cupos → `NextAvailability` (próxima fecha + waitlist).
8. **confirm** — resumen de reservas acumuladas (`confirmedBookings`); editar/añadir/continuar.
9. **payment** — si el negocio tiene métodos online (`getOnlinePaymentMethods`).
10. **done** — confirmación + descarga **ICS** generada en cliente.

## 3. Queries

| queryKey | Función | Cuándo |
|---|---|---|
| `["bl-session", uuid]` | `authenticate` | Al montar (JWT + compañía). |
| `["bl-locations", token]` | `getLocations` | Tras sesión. |
| `["bl-avail-base", customer, location, nextWeekday]` | `checkAvailability` (sin servicio/barbero) | Base: barberos + servicios de la sede. |
| `["bl-avail-slots", customer, location, barber, service, date]` | `checkAvailability` (con fecha) | Slots del día (datetime **y** welcome). |
| `["bl-barber-detail-services", barber, location]` | `getBarberDetail` | Reconciliar barbero. |
| `["bl-payment-methods", location]` | `getOnlinePaymentMethods` | Paso payment. |
| `["bl-welcome-next", …]` | `checkAvailability` (bucle) | Welcome: próxima fecha con cupos. |
| `["bl-next-avail", …]` | `checkAvailability` (bucle) | `NextAvailability`. |
| `["bl-other-barber", …]` | `checkAvailability` | Barberos alternativos. |

## 4. Mutations

- **`findOrCreate`** (phone): `findCustomerByPhone`; existe → `getLastAppointments` (welcome); no → `profile`. Detecta cliente **bloqueado**.
- **`submitProfile`**: `createCustomer`.
- **`book`** (confirm): **un `createBooking` por servicio** (backend acepta 1). `onSuccess`:
  - `addBooking(...)` → copia local en `my-bookings` (localStorage, legado).
  - `invalidateQueries(["bl-avail-base"])`.
  - `onBooked?.(fechas)`.
  - `setStep("done")`.

## 5. Welcome back — lógica destacada

- **Preselección:** `useEffect` (guardado con `step==="welcome"`) fija servicio/barbero/sede desde `lastBooking`.
- **Día sugerido (FOV):** `welcomeSuggested` = última visita + `customer_fov_cycle`, con tope en hoy. Es el día preseleccionado.
- **Ventana de 5 días:** `welcomeDays` = 2 antes + 2 después del sugerido (sin días pasados) + chip **"More"** → salta a `datetime` (calendario completo) conservando la selección.
- **Escaneo de disponibilidad:** si el día sugerido está **sin cupos**, `welcomeNextAvailQ` recorre hasta 14 días y **preselecciona** la próxima fecha con cupos, recentrando la ventana (`welcomeAnchor`). Muestra "Checking next dates…".
- **"Choose something different":** `startNewFromWelcome` limpia la preselección (servicio, barbero, fecha, hora, tab) y arranca el flujo completo; mantiene la sede para no invalidar la caché de disponibilidad.

## 6. Sub-componentes / helpers

- **`TimeGroups`** — slots de datetime por franja (mañana/tarde/noche).
- **`SlotScroller`** — carrusel **paginado** de horas (welcome): ancho uniforme (82px), sólo columnas completas (`overflow:hidden`, `justifyContent:center`), flechas ‹ › siempre presentes (deshabilitadas en extremos, alineadas al slot). **Ningún horario cortado.**
- **`NextAvailability`** — estado vacío de datetime: próxima fecha + **waitlist** (`addToWaitlist`, rangos MORNING/AFTERNOON/EVENING/ANYTIME).
- **`TrustFooter`** — badges (Secure booking · Takes less than 1 minute · Trusted by our clients) en una línea.
- **Anti-doble-reserva:** en datetime se ocultan horarios ya tomados por el mismo barbero en la misma sesión (`confirmedBookings`).

## 7. Chrome (header)

- **welcome:** sin barra; sólo **X flotante** arriba-derecha.
- **resto:** una **barra única**: `← atrás` · breadcrumb (Location › Service/Barber › Date & Time › Confirm) o título · `X`.
- **phone/profile/done:** X integrada junto al título.

## 8. i18n

Toda cadena visible pasa por `useT()` (clave = inglés). Traducciones ES en `lib/i18n.tsx`.
