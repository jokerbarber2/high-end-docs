---
title: Firebase
tags: [barberlytics, frontend, integrations, feature]
updated: 2026-07-20
type: feature
---
# Firebase

## Description

Firebase is Google's platform used by Barberlytics Web for:
1. **Firestore** — NoSQL database (initialized but with minimal use in the current frontend).
2. **Analytics** — automatic event tracking.
3. **Firebase Cloud Messaging (FCM)** — real-time push notifications to the browser.
4. **Firebase Auth (Anonymous)** — utility present but with no active flow (not to be confused with the SMS OTP, which runs on the own backend).

The project in use is `barberlytics-dev`.

## Configuration

### `src/firebaseConfig.js`
Exports the `firebaseConfig` object with the credentials of the `barberlytics-dev` project:
```js
export const firebaseConfig = {
    apiKey: "AIzaSyBeO64DMJkFYeWIqix4LbMEUiADxhiH4_s",
    authDomain: "barberlytics-dev.firebaseapp.com",
    projectId: "barberlytics-dev",
    storageBucket: "barberlytics-dev.firebasestorage.app",
    messagingSenderId: "828384681451",
    appId: "1:828384681451:web:20f5a6cc811bf53b9fcdae",
    measurementId: "G-D4LLZT6R7N"
};
```

### `src/firebase/config-firebase.jsx`
Initializes `app`, `analytics`, `messaging`, and `db` (Firestore). Exports `{ db, messaging }`. It contains a **copy** of `firebaseConfig` with a slightly different `storageBucket` (`.appspot.com` vs `.firebasestorage.app`) — a minor but real inconsistency.

### `public/firebase-messaging-sw.js`
Firebase Messaging service worker (required to receive push in the background). It must be in `public/` to be served from `/firebase-messaging-sw.js`.

### `public/notification-sound.mp3`
Optional sound for the notifications.

## Frontend usage

### 1. Push notifications (FCM)

**Generate a device token** (`src/utils/FirebaseUtil.jsx`):
```js
const token = await getToken(messaging, {
    vapidKey: "BIO0L-x_CMpzHALe_J-DC6wJfYx5V12IfblXolD2dUenXeLPnQ1e7UQgZiVV48tX1Pzn13W4SfSLlBqxcwcP8Ms"
});
```
The token is sent to the backend (possibly at login) so the server knows which device to send the pushes to.

**Receive foreground messages** (`src/components/organisms/MainHeader.jsx`, lines ~93-102):
```js
const unsubscribe = onMessage(messaging, (message) => {
    // update the notifications counter
    // reload history
});
```

See [[In-app Notifications]] for the full modal flow.

### 2. Firestore

`db` is exported but I found no active consumption in the review. Debt or a future feature.

### 3. Firebase Auth (Anonymous)

`FirebaseUtil.authenticateFirebase()` does `signInAnonymously(getAuth())` and `logoutFirebase()` does `signOut`. **There is no active use** of these functions in the app; the real login uses the backend with SMS OTP (see [[SMS & OTP]]).

## Related backend endpoints

Firebase Messaging does not consume backend endpoints directly from the browser — the backend sends the notifications to Google FCM. The frontend only:
- Generates and shares the token.
- Receives push via the service worker or `onMessage`.

## Implementation notes

- The `vapidKey` is hardcoded in `FirebaseUtil.jsx`. It should be in `env-*.js`.
- The `firebaseConfig` is duplicated (root and inside `firebase/`). Ideally centralize it.
- When moving to production, migrate to the `barberlytics-prod` project (or similar) and update the keys.
- The cross-subdomain communication for the "kiosk" uses `bl_*` cookies with the `.barberlytics.com` domain — not related to Firebase but coexisting with the OTP flow.

## Cross-links
- [[In-app Notifications]] — who consumes `onMessage` and `getToken`.
- [[Notifications Center]] — configuration of which events generate push.
- [[SMS & OTP]] — the real auth (it is not Firebase Auth).
