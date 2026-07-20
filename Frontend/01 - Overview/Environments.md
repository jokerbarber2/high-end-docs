# Environments

> Configuración de entornos (local, dev, staging, prod). Cómo se selecciona uno u otro.

## Ruta

`interno` — archivos `src/env-*.js`.

## Descripción

La app **no** usa variables de entorno de CRA (`REACT_APP_*`). En su lugar hay cuatro archivos JavaScript exportando un objeto `env` con la URL del backend y el prefijo de colecciones Firebase, más un ejemplo. El archivo activo se elige manualmente ajustando los imports a `env-local` (ver más abajo).

## Archivos

### `src/env-local.js` (archivo activo — el que se importa en el código)

```js
const env = {
    // urlBackend: "https://appd.barberlytics.com",
    urlBackend: "http://localhost:9000", // local
    collectionFirebase: "bookings_dev"
    // urlBackend: "https://backend-staging.barberlytics.com", // staging
    // collectionFirebase: "bookings_staging"
}
export default env;
```

Este es el archivo que efectivamente se importa (`import env from "../env-local"`). Contiene comentarios con URLs alternativas para hacer swap manual entre local, staging, prod, etc.

### `src/env-local.example.js`

Plantilla apuntando a `https://backend-local.barberlytics.com` con colección `bookings_dev`. Se copia a `env-local.js` cuando se clona el proyecto.

### `src/env-dev.js`

```js
const env = {
    urlBackend: "https://backend.barberlytics.com",
    collectionFirebase: "bookings_prod"
}
```

Nota: el nombre `dev` es engañoso, apunta a producción (parece un typo histórico).

### `src/env-staging.js`

```js
const env = {
    urlBackend: "https://backend-staging.barberlytics.com",
    collectionFirebase: "bookings_staging"
}
```

### `src/env-prod.js`

```js
const env = {
    urlBackend: "https://backend.barberlytics.com",
    collectionFirebase: "bookings_prod"
}
```

## Variables exportadas

| Variable | Tipo | Uso |
|----------|------|-----|
| `urlBackend` | string | `baseURL` de `axios` en `hooks/useFecth.js` y en llamadas directas de `Login.jsx` / `VerifyOTP.jsx`. |
| `collectionFirebase` | string | Prefijo de colecciones Firestore. Se concatena en `useCalendarUpdate.js`: `${prefix}_bookings`, `${prefix}_blocktimes`. |

## Cómo se selecciona un entorno

**Selección manual — no automática.**

Todos los `import env from "../env-local"` (o `"../../env-local"`) apuntan al archivo `env-local.js`. Para cambiar de entorno hay dos caminos:

1. Editar `env-local.js` y cambiar el `urlBackend`/`collectionFirebase` a la línea correspondiente (los otros valores están comentados).
2. Reemplazar el archivo `env-local.js` en el pipeline de build (por ejemplo copiar `env-prod.js` sobre `env-local.js` antes de `react-scripts build`).

Este mecanismo se ve reforzado por commits recientes como `d7530b09 update dns for ssl connection` y `65b74134 refactor: change backend url`, que modifican `env-local.js` directamente.

## Consumidores del env

Todos importan desde `env-local`. Buscar `env-local` en el repo devuelve las siguientes referencias principales:

- `src/hooks/useFecth.js` → `axios.create({ baseURL: env.urlBackend, ... })`.
- `src/hooks/useCalendarUpdate.js` → construye rutas de Firestore.
- `src/components/pages/Login.jsx` → `axios.post(env.urlBackend + "/login", ...)`.
- `src/components/pages/VerifyOTP.jsx` → `axios.post(env.urlBackend + "/verifylogin", ...)`.
- Otras pantallas que hacen requests puntuales fuera de `useFetch`.

## Notas / deuda técnica

- **Riesgo de commit accidental**: `env-local.js` está versionado (aparece en git) y suele contener URLs distintas por dev. Cualquier cambio se filtra al equipo. Idealmente `env-local.js` debería estar en `.gitignore` y usar `env-local.example.js` como plantilla — verificar `.gitignore` antes de cambiar el esquema.
- **`env-dev.js` apunta a producción**: es un naming histórico. Confirmar con el equipo si es intencional o si `dev` debería apuntar a un backend de desarrollo.
- **`firebaseConfig` está hardcodeado** en `src/firebaseConfig.js` y `src/firebase/config-firebase.jsx`, no toma en cuenta el entorno. Todos los entornos comparten el proyecto Firebase `barberlytics-dev`. La segregación por entorno se hace únicamente por prefijo de colección (`bookings_dev|staging|prod`).

## Enlaces

- `[[Tech Stack]]`
- `[[Firebase]]`
- `[[Services Layer]]`
