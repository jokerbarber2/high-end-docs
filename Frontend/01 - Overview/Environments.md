---
title: Environments
tags: [barberlytics, frontend, overview, overview]
updated: 2026-07-20
type: overview
---
# Environments

> Environment configuration (local, dev, staging, prod). How one is selected over another.

## Route

`internal` — `src/env-*.js` files.

## Description

The app does **not** use CRA environment variables (`REACT_APP_*`). Instead there are four JavaScript files exporting an `env` object with the backend URL and the Firebase collection prefix, plus an example. The active file is chosen manually by pointing the imports at `env-local` (see below).

## Files

### `src/env-local.js` (active file — the one imported by the code)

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

This is the file that is actually imported (`import env from "../env-local"`). It contains comments with alternative URLs for manually swapping between local, staging, prod, etc.

### `src/env-local.example.js`

A template pointing at `https://backend-local.barberlytics.com` with the `bookings_dev` collection. It is copied to `env-local.js` when the project is cloned.

### `src/env-dev.js`

```js
const env = {
    urlBackend: "https://backend.barberlytics.com",
    collectionFirebase: "bookings_prod"
}
```

Note: the `dev` name is misleading — it points at production (looks like a historical typo).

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

## Exported variables

| Variable | Type | Usage |
|----------|------|-----|
| `urlBackend` | string | `baseURL` for `axios` in `hooks/useFecth.js` and in direct calls from `Login.jsx` / `VerifyOTP.jsx`. |
| `collectionFirebase` | string | Firestore collection prefix. Concatenated in `useCalendarUpdate.js`: `${prefix}_bookings`, `${prefix}_blocktimes`. |

## How an environment is selected

**Manual selection — not automatic.**

All `import env from "../env-local"` (or `"../../env-local"`) statements point at the `env-local.js` file. To switch environments there are two paths:

1. Edit `env-local.js` and change `urlBackend`/`collectionFirebase` to the corresponding line (the other values are commented out).
2. Replace the `env-local.js` file in the build pipeline (for example, copy `env-prod.js` over `env-local.js` before `react-scripts build`).

This mechanism is reinforced by recent commits such as `d7530b09 update dns for ssl connection` and `65b74134 refactor: change backend url`, which modify `env-local.js` directly.

## Env consumers

They all import from `env-local`. Searching for `env-local` in the repo returns the following main references:

- `src/hooks/useFecth.js` → `axios.create({ baseURL: env.urlBackend, ... })`.
- `src/hooks/useCalendarUpdate.js` → builds Firestore paths.
- `src/components/pages/Login.jsx` → `axios.post(env.urlBackend + "/login", ...)`.
- `src/components/pages/VerifyOTP.jsx` → `axios.post(env.urlBackend + "/verifylogin", ...)`.
- Other screens that make one-off requests outside `useFetch`.

## Notes / technical debt

- **Risk of accidental commit**: `env-local.js` is versioned (it shows up in git) and usually contains different URLs per developer. Any change leaks to the team. Ideally `env-local.js` should be in `.gitignore`, using `env-local.example.js` as the template — check `.gitignore` before changing the scheme.
- **`env-dev.js` points at production**: this is historical naming. Confirm with the team whether it is intentional or whether `dev` should point at a development backend.
- **`firebaseConfig` is hardcoded** in `src/firebaseConfig.js` and `src/firebase/config-firebase.jsx`, and does not take the environment into account. All environments share the `barberlytics-dev` Firebase project. Per-environment segregation is done solely by collection prefix (`bookings_dev|staging|prod`).

## Links

- `[[Tech Stack]]`
- `[[Firebase]]`
- `[[Services Layer]]`
