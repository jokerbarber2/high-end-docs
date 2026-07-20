# 16 - Legal & Public

Documentación de pantallas públicas (accesibles sin autenticación) y elementos legales globales.

## Contenido

- [[Terms and Conditions]] — `/terms/terms-and-conditions`.
- [[Privacy Policies]] — `/terms/privacy-policies`.
- [[404]] — errorElement global de `react-router-dom`.
- [[SEO & Robots]] — `public/robots.txt` y meta `noindex` en `index.html`.
- [[Footer]] — componente global "Developed by Webtronick LLC" que aparece en todas las páginas públicas.

## Notas transversales

- La plataforma está **explícitamente no indexada**: `robots.txt` bloquea todos los bots y `<meta name="robots" content="noindex, nofollow, ...">` refuerza en HTML.
- Las páginas públicas usan `Container.jsx` como layout (aplica i18n y dark mode) y `errorElement={<Error404 />}` en cada rama del router.
- El branch/attribution del footer es `Developed by Webtronick LLC © <año>` con link a `https://webtronick.com`.
