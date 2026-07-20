# 15 - Profile & Notifications

Documentación del perfil personal del usuario y del sistema de notificaciones in-app (dropdown en el header).

## Contenido

- [[My Profile]] — `/profile`. Pantalla del usuario logueado con info personal, plan actual, métodos de pago e historial de facturas.
- [[Profile Configuration]] — `/configuration/profile/:id`. Formulario legacy de edición de datos personales (nombre, apellido, sexo, email, teléfono, fecha nacimiento, estado civil).
- [[In-app Notifications]] — Modal dropdown de notificaciones que aparece en `MainHeader` (organism). Consume `notifications/dashboard` y usa Firebase Messaging para push en tiempo real.

## Notas transversales

- El perfil actual tiene dos vistas paralelas: la nueva ([[My Profile]]) y la legacy ([[Profile Configuration]]). No están unificadas.
- Las notificaciones in-app dependen de Firebase Messaging (ver [[Firebase]]) para llegar en tiempo real, y del backend para el estado persistente (READ/UNREAD).
