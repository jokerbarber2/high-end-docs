# 17 - Integrations

Documentación de integraciones con servicios externos usadas por el frontend de Barberlytics Web.

## Contenido

- [[Firebase]] — Firestore, Analytics y Firebase Cloud Messaging (FCM) para push notifications.
- [[Payment Gateways]] — Stripe (para pagos de la sucursal), Bold (para tokenizar tarjeta de suscripción), Payment Devices (terminales POS físicas).
- [[SMS & OTP]] — Flujo completo de OTP por SMS desde el login hasta la sesión.
- [[Google Maps - Places]] — Estado real: NO implementado. Solo se guardan URLs de Google Maps y direcciones como texto libre.

## Resumen

| Integración | Estado | Usada por |
|---|---|---|
| Firebase Messaging | Activo (VAPID key hardcoded) | [[In-app Notifications]], `MainHeader` |
| Firebase Analytics | Activo | Auto (`getAnalytics(app)`) |
| Firestore | Inicializada, uso mínimo/deuda | `src/firebase/config-firebase.jsx` |
| Firebase Auth (Anonymous) | Utilidad presente, sin flujo activo | `FirebaseUtil.authenticateFirebase` |
| Stripe | Activo, config por sucursal | [[Payment Integration]] |
| Bold gateway | Activo para tokenizar tarjetas de suscripción | [[Manage Payment Method]] |
| SMS OTP | Backend propio (no Twilio directo desde front) | [[SMS & OTP]] |
| Google Maps / Places | **No implementado** | — |
| Google Analytics (GA4) | Activo (`G-Q68YH0RQQX`) | `public/index.html` |

Ver cada archivo para detalles técnicos.
