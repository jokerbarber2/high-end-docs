---
title: 15 - Profile & Notifications
tags: [barberlytics, frontend, profile-notifications, index]
updated: 2026-07-20
type: index
---
# 15 - Profile & Notifications

Documentation of the user's personal profile and the in-app notifications system (dropdown in the header).

## Contents

- [[My Profile]] — `/profile`. Screen for the logged-in user with personal info, current plan, payment methods, and invoice history.
- [[Profile Configuration]] — `/configuration/profile/:id`. Legacy form for editing personal data (first name, last name, sex, email, phone, birth date, marital status).
- [[In-app Notifications]] — Notifications dropdown modal that appears in `MainHeader` (organism). Consumes `notifications/dashboard` and uses Firebase Messaging for real-time push.

## Cross-cutting notes

- The current profile has two parallel views: the new one ([[My Profile]]) and the legacy one ([[Profile Configuration]]). They are not unified.
- In-app notifications depend on Firebase Messaging (see [[Firebase]]) to arrive in real time, and on the backend for the persistent state (READ/UNREAD).
