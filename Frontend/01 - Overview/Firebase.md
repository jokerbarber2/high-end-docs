# Firebase

> Cómo la app usa Firebase: Firestore (calendario en tiempo real), Cloud Messaging (push web) y Auth (login anónimo para acceder a Firestore). **No** usa Firebase Phone Auth para el login.

## Ruta

`interno` — `src/firebase/config-firebase.jsx`, `src/firebaseConfig.js`, `src/utils/FirebaseUtil.jsx`, `public/firebase-messaging-sw.js`, `src/hooks/useCalendarUpdate.js`, `src/components/organisms/MainHeader.jsx`.

## Descripción

Firebase se usa para tres cosas:

1. **Firestore** — suscripción en tiempo real a bookings y block-times del calendario (`onSnapshot`).
2. **Cloud Messaging (FCM)** — push notifications al navegador. `onMessage` en foreground, `onBackgroundMessage` en el service worker.
3. **Firebase Auth** — sólo `signInAnonymously` para poder leer Firestore. El **login real** (número de teléfono + OTP) va contra el backend propio; no interviene Firebase.

## Config

**Hay dos archivos de config con valores idénticos**:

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

Usado por `components/App.jsx`:

```js
useEffect(() => {
    if (!getApp().name) {          // idempotencia
        initializeApp(firebaseConfig);
    }
}, []);
```

### `src/firebase/config-firebase.jsx`

```js
const app = initializeApp(firebaseConfig);   // ojo: mismo config pero .appspot.com en storageBucket
const analytics = getAnalytics(app);
const messaging = getMessaging(app);
const db        = getFirestore(app);
export { db, messaging };
```

Este segundo archivo hace `initializeApp` **de nuevo** al ser importado (side effect). Adicionalmente inicializa `analytics`, `messaging` y `db`. La discrepancia con `firebaseConfig.js`: aquí el `storageBucket` es `barberlytics-dev.appspot.com` mientras el de `firebaseConfig.js` es `barberlytics-dev.firebasestorage.app`. Firebase acepta ambos, pero conviene alinearlos.

### Service worker de FCM

`public/firebase-messaging-sw.js` — service worker separado que Firebase Messaging necesita para push en background. Usa la versión compat 10.11.1:

```js
importScripts('https://www.gstatic.com/firebasejs/10.11.1/firebase-app-compat.js');
importScripts('https://www.gstatic.com/firebasejs/10.11.1/firebase-messaging-compat.js');
firebase.initializeApp(firebaseConfig);
messaging.onBackgroundMessage(payload => self.registration.showNotification(...));
```

**Todos los entornos apuntan al mismo proyecto Firebase (`barberlytics-dev`)**. La separación por entorno se hace solamente por prefijo de colección Firestore (`env.collectionFirebase = "bookings_dev" | "bookings_staging" | "bookings_prod"`).

## Firebase Auth (`signInAnonymously`)

`src/utils/FirebaseUtil.jsx`:

```js
const authenticateFirebase = async () => {
    await signInAnonymously(getAuth()).then(u => console.log("FB OK"));
};
```

Se llama desde `MainHeader.jsx#authFirebase()` en el primer render si `localStorage.firebaseToken` es null:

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

Al hacer logout se llama `fireabseUtil.logoutFirebase()` (`signOut(getAuth())`) y se hace `DELETE notifications/firebase/users/tokens/${token}` para desregistrar el token en el backend.

## Firebase Cloud Messaging (FCM)

### Generación del token web

`FirebaseUtil.generateToken`:

```js
const token = await getToken(messaging, {
    vapidKey: "BIO0L-x_CMpzHALe_J-DC6wJfYx5V12IfblXolD2dUenXeLPnQ1e7UQgZiVV48tX1Pzn13W4SfSLlBqxcwcP8Ms"
});
```

El VAPID key está hardcodeado en el código.

### Persistencia del token

- Se guarda en `localStorage.firebaseToken`.
- Se registra en el backend con `POST /notifications/firebase/users/tokens` (`firebaseusertoken_token`, `firebaseusertoken_platform: "WEB"`).

### Recepción foreground

`MainHeader.jsx`:

```js
useEffect(() => {
    const unsubscribe = onMessage(messaging, (message) => {
        getNotifications();                 // recarga la lista del bell
        setNotificationShow(true);
        if (localStorage.getItem("interactive") === "true") {
            document.querySelector('audio').play();  // sonido
        }
    });
    return () => unsubscribe();
}, [messaging]);
```

El flag `interactive` se pone en `"true"` en el primer click del usuario para evitar el error de autoplay del navegador.

### Recepción background

Manejado por `public/firebase-messaging-sw.js` con `onBackgroundMessage` → `self.registration.showNotification`.

## Firebase Firestore

Se usan **dos colecciones** con prefijo por entorno:

- `${env.collectionFirebase}_bookings` — citas.
- `${env.collectionFirebase}_blocktimes` — bloqueos de agenda.

Los hooks `useCalendarGetUpdateByAllBarbers(company, location, date)` y `useCalendarGetUpdateByBarber(company, location, date, barber)` en `src/hooks/useCalendarUpdate.js` se suscriben con `onSnapshot` y devuelven `{ bookingsRealTime, blockTimesRealTime }`. Ver `[[Services Layer]]` para el detalle.

## No usa Firebase Phone Auth

El **login** por teléfono + OTP se hace **contra el backend propio**, no contra Firebase:

- `POST env.urlBackend/login` con `{ fuser: phone }` (`Login.jsx`).
- Backend envía el SMS con el OTP.
- `POST env.urlBackend/verifylogin` con `{ fuser, fotp, company_id }` (`VerifyOTP.jsx`) devuelve el `token` de sesión.

No se importa `signInWithPhoneNumber` ni `RecaptchaVerifier` de `firebase/auth` en ningún lado.

## Uso en `Analytics`

`config-firebase.jsx` inicializa `getAnalytics(app)` pero no se ve un consumo explícito posterior. Simplemente por importar el archivo (por ejemplo desde `MainHeader.jsx` al pedir `messaging`), Analytics arranca y empieza a reportar `pageview` automáticos.

## Notas / hallazgos

- **Doble init de Firebase** — `App.jsx` (via `firebaseConfig.js`) y el `import` de `firebase/config-firebase.jsx` (via `MainHeader.jsx`) inicializan la app. El `if (!getApp().name)` de `App.jsx` evita el crash, pero es frágil (`getApp()` lanza si no hay ninguna app registrada previamente; funciona porque `MainHeader.jsx` importa `config-firebase.jsx` — que inicializa la app — antes de que el `useEffect` de `App.jsx` corra). Consolidar en un único `initializeApp`.
- **`storageBucket` inconsistente** entre `firebaseConfig.js` (`.firebasestorage.app`) y `firebase/config-firebase.jsx` (`.appspot.com`). Ambos apuntan al mismo bucket pero mejor unificar.
- **`firebaseConfig` hardcodeado en 3 lugares** (`firebaseConfig.js`, `config-firebase.jsx`, `firebase-messaging-sw.js`) — cualquier cambio de proyecto Firebase requiere editar los tres. El service worker es un archivo estático que no puede importar módulos ES, así que la duplicación con el SW es difícil de evitar; los dos JS del `src/` sí deberían compartir el mismo archivo.
- **Todos los ambientes usan el mismo proyecto Firebase `barberlytics-dev`**. La separación se hace solo por prefijo de colección (`bookings_dev`, `bookings_staging`, `bookings_prod`). Auth, Analytics, Messaging y todo el tráfico se mezclan en el mismo proyecto.
- **VAPID key hardcodeado** en `FirebaseUtil.generateToken` — mover a env cuando se soporte separación real por proyectos.
- **Variable typo**: `fireabseUtil` (falta la 's') se usa como nombre de variable local en `MainHeader.jsx`. Puramente estético pero repetido; el nombre del módulo (`FirebaseUtil`) está bien escrito.

## Enlaces

- `[[Architecture]]`
- `[[Environments]]`
- `[[Services Layer]]`
