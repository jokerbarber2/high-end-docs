# SEO & Robots

## Ruta

Archivos estáticos:
- `public/robots.txt`
- `public/index.html` (meta tags)

## Funcional

### Descripción
Configuración explícita para que la plataforma **no sea indexada** por buscadores. Barberlytics Web está en fase pre-lanzamiento (o simplemente decide no aparecer en resultados de búsqueda), por lo que:

- `robots.txt` bloquea a todos los crawlers.
- `index.html` incluye meta tags `noindex, nofollow, noarchive, nosnippet, noimageindex` para reforzar en HTML.

Esto aplica a **todo** el dominio, incluyendo las páginas públicas de Terms, Privacy y Login.

### Contenido de `robots.txt`

```
# https://www.robotstxt.org/robotstxt.html
# La plataforma todavía no debe estar indexada — bloqueamos todo crawling.
User-agent: *
Disallow: /

# Bloquear específicamente los bots más comunes por si ignoran el "*"
User-agent: Googlebot
Disallow: /

User-agent: Bingbot
Disallow: /

User-agent: Slurp
Disallow: /

User-agent: DuckDuckBot
Disallow: /

User-agent: Baiduspider
Disallow: /

User-agent: YandexBot
Disallow: /
```

### Meta tags en `index.html`

```html
<meta name="description" content="Generic Dashboard" />
<meta name="robots" content="noindex, nofollow, noarchive, nosnippet, noimageindex" />
<meta name="googlebot" content="noindex, nofollow, noarchive, nosnippet, noimageindex" />
<meta name="bingbot" content="noindex, nofollow, noarchive, nosnippet" />
```

### Roles con acceso
No aplica — es configuración estática.

---

## Técnico

### Archivos
- `public/robots.txt` — se sirve desde la raíz del dominio.
- `public/index.html` — template de Create React App.
- `public/manifest.json` — PWA manifest (no analizado aquí).
- `public/favicon.png`, `public/img/*` — assets.

### Analytics
- `index.html` incluye Google Tag (`gtag('config', 'G-Q68YH0RQQX')`) → hay tracking de GA aunque no haya SEO.

### Notas de implementación
- Cuando el producto salga de beta y se quiera indexar, hay que:
  1. Cambiar `robots.txt` a `Allow: /` selectivo.
  2. Quitar los meta tags `noindex` del `index.html`.
  3. Actualizar `<meta name="description">` (hoy dice `Generic Dashboard`).
  4. Añadir `sitemap.xml` y `<title>` mejorado (hoy `Barberlytcis Dashboard` con typo).
- Enlaces cruzados: [[Footer]], [[Terms and Conditions]], [[404]].
