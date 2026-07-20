---
title: 17 - Integrations
tags: [barberlytics, frontend, integrations, index]
updated: 2026-07-20
type: index
---
# 17 - Integrations

Documentation of integrations with external services used by the Barberlytics Web frontend.

## Contents

- [[Firebase]] — Firestore, Analytics, and Firebase Cloud Messaging (FCM) for push notifications.
- [[Payment Gateways]] — Stripe (for the location's payments), Bold (to tokenize the subscription card), Payment Devices (physical POS terminals).
- [[SMS & OTP]] — Full OTP-over-SMS flow from login to the session.
- [[Google Maps - Places]] — Actual status: NOT implemented. Only Google Maps URLs and addresses are stored as free text.

## Summary

| Integration | Status | Used by |
|---|---|---|
| Firebase Messaging | Active (VAPID key hardcoded) | [[In-app Notifications]], `MainHeader` |
| Firebase Analytics | Active | Auto (`getAnalytics(app)`) |
| Firestore | Initialized, minimal use/debt | `src/firebase/config-firebase.jsx` |
| Firebase Auth (Anonymous) | Utility present, no active flow | `FirebaseUtil.authenticateFirebase` |
| Stripe | Active, config per location | [[Payment Integration]] |
| Bold gateway | Active to tokenize subscription cards | [[Manage Payment Method]] |
| SMS OTP | Own backend (not Twilio directly from the front) | [[SMS & OTP]] |
| Google Maps / Places | **Not implemented** | — |
| Google Analytics (GA4) | Active (`G-Q68YH0RQQX`) | `public/index.html` |

See each file for technical details.
