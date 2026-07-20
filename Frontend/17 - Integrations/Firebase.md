# Firebase

## Descripción

Firebase es la plataforma de Google usada por Barberlytics Web para:
1. **Firestore** — base de datos NoSQL (inicializada pero uso mínimo en el frontend actual).
2. **Analytics** — tracking automático de eventos.
3. **Firebase Cloud Messaging (FCM)** — push notifications en tiempo real hacia el navegador.
4. **Firebase Auth (Anonymous)** — utilidad presente pero sin flujo activo (no confundir con el OTP por SMS, que corre en el backend propio).

El proyecto en uso es `barberlytics-dev`.

## Configuración

### `src/firebaseConfig.js`
Exporta el objeto `firebaseConfig` con las credenciales del proyecto `barberlytics-dev`:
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
Inicializa `app`, `analytics`, `messaging` y `db` (Firestore). Exporta `{ db, messaging }`. Contiene una **copia** del `firebaseConfig` con un `storageBucket` ligeramente diferente (`.appspot.com` vs `.firebasestorage.app`) — inconsistencia menor pero real.

### `public/firebase-messaging-sw.js`
Service worker de Firebase Messaging (requerido para recibir push en background). Debe estar en `public/` para servirse desde `/firebase-messaging-sw.js`.

### `public/notification-sound.mp3`
Sonido opcional para las notificaciones.

## Uso en el frontend

### 1. Push notifications (FCM)

**Generar token de dispositivo** (`src/utils/FirebaseUtil.jsx`):
```js
const token = await getToken(messaging, {
    vapidKey: "BIO0L-x_CMpzHALe_J-DC6wJfYx5V12IfblXolD2dUenXeLPnQ1e7UQgZiVV48tX1Pzn13W4SfSLlBqxcwcP8Ms"
});
```
El token se envía al backend (posiblemente en el login) para que el server sepa a qué dispositivo mandar los pushes.

**Recibir mensajes en foreground** (`src/components/organisms/MainHeader.jsx`, líneas ~93-102):
```js
const unsubscribe = onMessage(messaging, (message) => {
    // actualizar contador de notificaciones
    // recargar historial
});
```

Ver [[In-app Notifications]] para el flujo completo del modal.

### 2. Firestore

`db` se exporta pero no encontré consumo activo en la revisión. Deuda o feature futura.

### 3. Firebase Auth (Anonymous)

`FirebaseUtil.authenticateFirebase()` hace `signInAnonymously(getAuth())` y `logoutFirebase()` hace `signOut`. **No hay uso activo** de estas funciones en la app; el login real usa el backend con OTP por SMS (ver [[SMS & OTP]]).

## Endpoints backend relacionados

Firebase Messaging no consume endpoints del backend directamente desde el navegador — el backend envía las notificaciones a Google FCM. El frontend solo:
- Genera y comparte el token.
- Recibe push vía service worker o `onMessage`.

## Notas de implementación

- El `vapidKey` está hardcoded en `FirebaseUtil.jsx`. Debería estar en `env-*.js`.
- El `firebaseConfig` está duplicado (raíz y dentro de `firebase/`). Idealmente centralizar.
- Cuando se pase a producción hay que migrar al proyecto `barberlytics-prod` (o similar) y actualizar las claves.
- La comunicación cross-subdomain para el "kiosk" usa cookies `bl_*` con dominio `.barberlytics.com` — no está relacionado con Firebase pero convive con el flujo de OTP.

## Enlaces cruzados
- [[In-app Notifications]] — quién consume `onMessage` y `getToken`.
- [[Notifications Center]] — configuración de qué eventos generan push.
- [[SMS & OTP]] — auth real (no es Firebase Auth).
