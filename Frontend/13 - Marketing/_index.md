---
title: 13 - Marketing
tags: [barberlytics, frontend, marketing, index]
updated: 2026-07-20
type: index
---
# 13 - Marketing

Documentation of everything related to marketing, digital channels, notifications, and customer reputation in Barberlytics Web.

## Contents

- [[Notifications Center]] — Center for configuring push/email notifications per profile (owner, admin, commission barber, rent barber, front-desk, customer).
- [[Channels]] — Digital channels tracked in the marketing dashboard (Google, Facebook, Instagram, TikTok, WhatsApp, direct).
- [[Reputation Overview]] — General strategy for customer reputation and satisfaction. Cross-link to [[Customer Reputation]].

## Cross-cutting notes

- Digital channels are **reporting only**: there is no active integration with Meta/Google Ads APIs. Attribution is entered manually when creating/editing online bookings (UTM parameters) or from `Online Booking` when the link is shared.
- Notifications depend on the backend (endpoint `notifications/center`) and on the FCM token issued by Firebase Messaging. See [[Firebase]] and [[In-app Notifications]].
- Reputation belongs to the Customers module but connects to marketing through reviews and NPS.
