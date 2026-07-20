---
title: SEO & Robots
tags: [barberlytics, frontend, legal-public, feature]
updated: 2026-07-20
type: feature
---
# SEO & Robots

## Route

Static files:
- `public/robots.txt`
- `public/index.html` (meta tags)

## Functional

### Description
Explicit configuration so the platform is **not indexed** by search engines. Barberlytics Web is in a pre-launch phase (or simply decides not to appear in search results), so:

- `robots.txt` blocks all crawlers.
- `index.html` includes `noindex, nofollow, noarchive, nosnippet, noimageindex` meta tags to reinforce it in HTML.

This applies to the **entire** domain, including the public Terms, Privacy, and Login pages.

### Content of `robots.txt`

```
# https://www.robotstxt.org/robotstxt.html
# The platform must not be indexed yet — we block all crawling.
User-agent: *
Disallow: /

# Specifically block the most common bots in case they ignore the "*"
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

### Meta tags in `index.html`

```html
<meta name="description" content="Generic Dashboard" />
<meta name="robots" content="noindex, nofollow, noarchive, nosnippet, noimageindex" />
<meta name="googlebot" content="noindex, nofollow, noarchive, nosnippet, noimageindex" />
<meta name="bingbot" content="noindex, nofollow, noarchive, nosnippet" />
```

### Roles with access
Not applicable — it is static configuration.

---

## Technical

### Files
- `public/robots.txt` — served from the domain root.
- `public/index.html` — Create React App template.
- `public/manifest.json` — PWA manifest (not analyzed here).
- `public/favicon.png`, `public/img/*` — assets.

### Analytics
- `index.html` includes Google Tag (`gtag('config', 'G-Q68YH0RQQX')`) → there is GA tracking even though there is no SEO.

### Implementation notes
- When the product leaves beta and you want to index it, you must:
  1. Change `robots.txt` to a selective `Allow: /`.
  2. Remove the `noindex` meta tags from `index.html`.
  3. Update `<meta name="description">` (today it says `Generic Dashboard`).
  4. Add `sitemap.xml` and an improved `<title>` (today `Barberlytcis Dashboard`, with a typo).
- Cross-links: [[Footer]], [[Terms and Conditions]], [[404]].
