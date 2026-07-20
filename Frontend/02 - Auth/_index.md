---
title: 02 - Auth
tags: [barberlytics, frontend, auth, index]
updated: 2026-07-20
type: index
---
# 02 - Auth

Public authentication for Barberlytics Web: sign-in via phone OTP, registration, recovery, support, and post-login onboarding.

## Index

| Feature | Route | File |
|---------|------|---------|
| Login | `/authenticate` | [[Login]] |
| OTP Verification | `/authenticate/verifyotp` | [[OTP Verification]] |
| Signup | `/authenticate/signup` | [[Signup]] |
| Forgot Number | `/authenticate/forgot-number` | [[Forgot Number]] |
| Contact | `/authenticate/contact` | [[Contact]] |
| Blocked User | `/authenticate/blocked` | [[Blocked User]] |
| Import Customer Onboarding | `/authenticate/import-customer` | [[Import Customer Onboarding]] |
| Change Number | `/change-number/:id` | [[Change Number]] |

## Cross-cutting notes

- Every screen uses the `src/components/theme/Barberlytics/pages/Container.jsx` layout (it initializes `i18next` and applies the light/dark theme).
- The logo is chosen based on dark mode (`prefers-color-scheme` or `localStorage.theme`).
- The language is persisted in `localStorage.language` (ES/EN).
- The OTP is handled against the backend's own endpoints (not Firebase Auth for the web flow).
- On OTP, shared `bl_*` cookies are stored on `.barberlytics.com` for the cross-subdomain kiosk (see `Logout` in `src/utils/BoldLogin.js`).
- The session can be closed from anywhere with `Logout().closeSession()` from the same util.
