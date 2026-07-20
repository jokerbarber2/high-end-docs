# 13 - Marketing

Documentación de todo lo relacionado con marketing, canales digitales, notificaciones y reputación del cliente en Barberlytics Web.

## Contenido

- [[Notifications Center]] — Centro de configuración de notificaciones push/email por perfil (owner, admin, barbero comisión, barbero renta, front-desk, cliente).
- [[Channels]] — Canales digitales rastreados en el dashboard de marketing (Google, Facebook, Instagram, TikTok, WhatsApp, direct).
- [[Reputation Overview]] — Estrategia general de reputación y satisfacción del cliente. Cross-link a [[Customer Reputation]].

## Notas transversales

- Los canales digitales son **solo de reporte**: no hay integración activa con APIs de Meta/Google Ads. La atribución se ingresa manualmente al crear/editar reservas online (parámetros UTM) o desde `Online Booking` cuando se comparte el link.
- Las notificaciones dependen del backend (endpoint `notifications/center`) y del token de FCM emitido por Firebase Messaging. Ver [[Firebase]] y [[In-app Notifications]].
- La reputación pertenece al módulo de Customers pero se conecta a marketing por reseñas y NPS.
