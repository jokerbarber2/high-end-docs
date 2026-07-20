---
title: Firebase
tags: [barberlytics, frontend, overview, overview]
updated: 2026-07-20
type: overview
---
# Firebase

> How the app uses Firebase: Firestore (real-time calendar), Cloud Messaging (web push) and Auth (anonymous login to access Firestore). It does **not** use Firebase Phone Auth for login.

## Route

`internal` — `src/firebase/config-firebase.jsx`, `src/firebaseConfig.js`, `src/utils/FirebaseUtil.jsx`, `public/firebase-messaging-sw.js`, `src/hooks/useCalendarUpdate.js`, `src/components/organisms/MainHeader.jsx`.

## Description

Firebase is used for three things:

1. **Firestore** — real-time subscription to calendar bookings and block-times (`onSnapshot`).
2. **Cloud Messaging (FCM)** — push notifications to the browser. `onMessage` in the foreground, `onBackgroundMessage` in the service worker.
3. **Firebase Auth** — only `signInAnonymously` in order to read Firestore. The **real login** (phone number + OTP) goes against the app's own backend; Firebase is not involved.

## Config

**There are two config files with identical values**:

### `src/firebaseConfig.js`

```js
export const firebaseConfig = {
    apiKey:            "AIzaSyBeO64DMJkFYeWIqix4LbMEUiADxhiH4_s",
    authDomain:        "barberlytics-dev.firebaseapp.com",
    projectId:         "barberlytics-dev",
    storageBucket:     "barberlytics-dev.firebasestorage.app",
    messagingSenderId: "828384681451",
    appId:             "1:828384681451:web:20f5a6cc811bf53b9fcdae",
    measurementId:     "G-D4LLZT6R7N"
};
```

Used by `components/App.jsx`:

```js
useEffect(() => {
    if (!getApp().name) {          // idempotency
        initializeApp(firebaseConfig);
    }
}, []);
```

### `src/firebase/config-firebase.jsx`

```js
const app = initializeApp(firebaseConfig);   // note: same config but .appspot.com in storageBucket
const analytics = getAnalytics(app);
const messaging = getMessaging(app);
const db        = getFirestore(app);
export { db, messaging };
```

This second file calls `initializeApp` **again** when imported (side effect). It additionally initializes `analytics`, `messaging` and `db`. The discrepancy with `firebaseConfig.js`: here the `storageBucket` is `barberlytics-dev.appspot.com` while the one in `firebaseConfig.js` is `barberlytics-dev.firebasestorage.app`. Firebase accepts both, but they should be aligned.

### FCM service worker

`public/firebase-messaging-sw.js` — a separate service worker that Firebase Messaging needs for background push. It uses compat version 10.11.1:

```js
importScripts('https://www.gstatic.com/firebasejs/10.11.1/firebase-app-compat.js');
importScripts('https://www.gstatic.com/firebasejs/10.11.1/firebase-messaging-compat.js');
firebase.initializeApp(firebaseConfig);
messaging.onBackgroundMessage(payload => self.registration.showNotification(...));
```

**All environments point at the same Firebase project (`barberlytics-dev`)**. Per-environment separation is done only by Firestore collection prefix (`env.collectionFirebase = "bookings_dev" | "bookings_staging" | "bookings_prod"`).

## Firebase Auth (`signInAnonymously`)

`src/utils/FirebaseUtil.jsx`:

```js
const authenticateFirebase = async () => {
    await signInAnonymously(getAuth()).then(u => console.log("FB OK"));
};
```

It is called from `MainHeader.jsx#authFirebase()` on the first render if `localStorage.firebaseToken` is null:

```js
if (localStorage.getItem("firebaseToken") === null) {
    authFirebase();
}

const authFirebase = async () => {
    fireabseUtil.authenticateFirebase();          // signInAnonymously
    let tokenFirebase = await fireabseUtil.generateToken(); // FCM token
    localStorage.setItem("firebaseToken", tokenFirebase);
    handleSubmitToken();                          // POST notifications/firebase/users/tokens
};
```

On logout, `fireabseUtil.logoutFirebase()` (`signOut(getAuth())`) is called and a `DELETE notifications/firebase/users/tokens/${token}` is issued to unregister the token in the backend.

## Firebase Cloud Messaging (FCM)

### Web token generation

`FirebaseUtil.generateToken`:

```js
const token = await getToken(messaging, {
    vapidKey: "BIO0L-x_CMpzHALe_J-DC6wJfYx5V12IfblXolD2dUenXeLPnQ1e7UQgZiVV48tX1Pzn13W4SfSLlBqxcwcP8Ms"
});
```

The VAPID key is hardcoded in the code.

### Token persistence

- Stored in `localStorage.firebaseToken`.
- Registered with the backend via `POST /notifications/firebase/users/tokens` (`firebaseusertoken_token`, `firebaseusertoken_platform: "WEB"`).

### Foreground reception

`MainHeader.jsx`:

```js
useEffect(() => {
    const unsubscribe = onMessage(messaging, (message) => {
        getNotifications();                 // reloads the bell list
        setNotificationShow(true);
        if (localStorage.getItem("interactive") === "true") {
            document.querySelector('audio').play();  // sound
        }
    });
    return () => unsubscribe();
}, [messaging]);
```

The `interactive` flag is set to `"true"` on the user's first click to avoid the browser's autoplay error.

### Background reception

Handled by `public/firebase-messaging-sw.js` with `onBackgroundMessage` → `self.registration.showNotification`.

## Firebase Firestore

**Two collections** are used, prefixed per environment:

- `${env.collectionFirebase}_bookings` — appointments.
- `${env.collectionFirebase}_blocktimes` — schedule blocks.

The hooks `useCalendarGetUpdateByAllBarbers(company, location, date)` and `useCalendarGetUpdateByBarber(company, location, date, barber)` in `src/hooks/useCalendarUpdate.js` subscribe with `onSnapshot` and return `{ bookingsRealTime, blockTimesRealTime }`. See `[[Services Layer]]` for details.

## Does not use Firebase Phone Auth

The phone + OTP **login** is done **against the app's own backend**, not against Firebase:

- `POST env.urlBackend/login` with `{ fuser: phone }` (`Login.jsx`).
- The backend sends the SMS with the OTP.
- `POST env.urlBackend/verifylogin` with `{ fuser, fotp, company_id }` (`VerifyOTP.jsx`) returns the session `token`.

Neither `signInWithPhoneNumber` nor `RecaptchaVerifier` from `firebase/auth` is imported anywhere.

## Usage in `Analytics`

`config-firebase.jsx` initializes `getAnalytics(app)` but no explicit downstream consumption is visible. Simply by importing the file (for example from `MainHeader.jsx` when requesting `messaging`), Analytics starts up and begins reporting automatic `pageview` events.

## Notes / findings

- **Double Firebase init** — `App.jsx` (via `firebaseConfig.js`) and the `import` of `firebase/config-firebase.jsx` (via `MainHeader.jsx`) both initialize the app. The `if (!getApp().name)` guard in `App.jsx` prevents the crash, but it is fragile (`getApp()` throws if there is no previously registered app; it works because `MainHeader.jsx` imports `config-firebase.jsx` — which initializes the app — before `App.jsx`'s `useEffect` runs). Consolidate into a single `initializeApp`.
- **Inconsistent `storageBucket`** between `firebaseConfig.js` (`.firebasestorage.app`) and `firebase/config-firebase.jsx` (`.appspot.com`). Both point at the same bucket, but it is better to unify.
- **`firebaseConfig` hardcoded in 3 places** (`firebaseConfig.js`, `config-firebase.jsx`, `firebase-messaging-sw.js`) — any Firebase project change requires editing all three. The service worker is a static file that cannot import ES modules, so duplication with the SW is hard to avoid; the two JS files under `src/` should share the same file.
- **All environments use the same Firebase project `barberlytics-dev`**. Separation is done only by collection prefix (`bookings_dev`, `bookings_staging`, `bookings_prod`). Auth, Analytics, Messaging and all traffic are mixed in the same project.
- **VAPID key hardcoded** in `FirebaseUtil.generateToken` — move to env when real per-project separation is supported.
- **Variable typo**: `fireabseUtil` (missing the 's') is used as a local variable name in `MainHeader.jsx`. Purely cosmetic but repeated; the module name (`FirebaseUtil`) is spelled correctly.

## Links

- `[[Architecture]]`
- `[[Environments]]`
- `[[Services Layer]]`
