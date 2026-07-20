# 02 - Auth

Autenticación pública de Barberlytics Web: ingreso vía OTP telefónico, registro, recuperación, soporte y onboarding post-login.

## Índice

| Feature | Ruta | Archivo |
|---------|------|---------|
| Login | `/authenticate` | [[Login]] |
| OTP Verification | `/authenticate/verifyotp` | [[OTP Verification]] |
| Signup | `/authenticate/signup` | [[Signup]] |
| Forgot Number | `/authenticate/forgot-number` | [[Forgot Number]] |
| Contact | `/authenticate/contact` | [[Contact]] |
| Blocked User | `/authenticate/blocked` | [[Blocked User]] |
| Import Customer Onboarding | `/authenticate/import-customer` | [[Import Customer Onboarding]] |
| Change Number | `/change-number/:id` | [[Change Number]] |

## Notas transversales

- Todas las pantallas usan el layout `src/components/theme/Barberlytics/pages/Container.jsx` (inicializa `i18next` y aplica el tema claro/oscuro).
- El logo se elige por dark mode (`prefers-color-scheme` o `localStorage.theme`).
- El idioma se persiste en `localStorage.language` (ES/EN).
- El OTP se maneja contra endpoints propios del backend (no Firebase Auth para el flujo web).
- En OTP se guardan cookies `bl_*` compartidas en `.barberlytics.com` para el kiosk cross-subdomain (ver `Logout` en `src/utils/BoldLogin.js`).
- La sesión se cierra desde cualquier parte con `Logout().closeSession()` del mismo util.
