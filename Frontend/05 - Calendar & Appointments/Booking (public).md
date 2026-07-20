# Booking (public)

## Ruta

`/booking` — pantalla stub del booking público.

## Funcional

### Descripción
Placeholder / test screen del flow de booking público (cliente final que reserva en línea sin estar logueado a la barbería). Actualmente NO tiene flow real: sólo muestra un botón "Open modal" que abre un modal vacío con la palabra "Children". El módulo real de booking público está en desarrollo.

### Flujos
1. Usuario abre `/booking`.
2. Ve un botón "Open modal".
3. Click → abre `ModalBooking` con contenido dummy.

**Flujos alternativos / edge cases**
- Ninguno funcional. Es una pantalla de test.

### Roles con acceso
- La ruta está dentro del layout autenticado (`<App />` en `Router.jsx`), lo que es inconsistente con la idea de "booking público". Cualquier usuario logueado la puede ver, pero no hay acción real.

### Sub-funcionalidades / acciones
- Abrir modal placeholder.

---

## Técnico

### Componentes existentes en `src/components/Migrar/BookingFlow/`
- `screens/TestScreen.jsx` — la pantalla stub actual (25 líneas). Es el componente montado en `/booking`.
- `components/Modal/ModalBooking.jsx` — modal derecho reusable (variante "booking" del `RightModal2` general, con clases CSS propias `rightmodal-*-booking`).
- `components/Modal/ModalBooking.css`.
- `components/AppointmentSummaryCard/AppointmentSummaryCard.jsx` + `.css` — card resumen de appointment; NB: existe otra versión en `src/components/atoms/Cards/Categories/AppointmentSummaryCard.jsx` que es la que se usa en el resto de la app (checkout, calendar view, modales POS). La versión de `BookingFlow/` parece un fork independiente sin consumidores.

### Estado y contextos
- Sólo `useState` local para la visibilidad del modal.

### Endpoints consumidos
- Ninguno.

### Dependencias externas
- Ninguna especial.

### Notas de implementación
- **Feature en construcción**: el módulo `BookingFlow/` está prácticamente vacío. Sólo hay 1 screen (`TestScreen`) y 2 componentes reusables (uno de los cuales duplica funcionalidad ya existente en `atoms/`).
- **Deuda técnica**: consolidar la duplicación de `AppointmentSummaryCard` — decidir si `BookingFlow/components/AppointmentSummaryCard` es un fork intencional o si conviene borrar y usar la versión de `atoms/`.
- **TestScreen** en producción (importado en Router.jsx:159 y montado en `/booking`) — considerar sacar de la ruta hasta que el flow real esté listo, o al menos moverlo detrás de un feature flag.
- Enlaces cruzados: [[Calendar]] (calendario interno, no público).
