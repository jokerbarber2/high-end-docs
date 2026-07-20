---
title: 16 - Legal & Public
tags: [barberlytics, frontend, legal-public, index]
updated: 2026-07-20
type: index
---
# 16 - Legal & Public

Documentation of public screens (accessible without authentication) and global legal elements.

## Contents

- [[Terms and Conditions]] — `/terms/terms-and-conditions`.
- [[Privacy Policies]] — `/terms/privacy-policies`.
- [[404]] — global `errorElement` of `react-router-dom`.
- [[SEO & Robots]] — `public/robots.txt` and the `noindex` meta in `index.html`.
- [[Footer]] — global "Developed by Webtronick LLC" component that appears on all public pages.

## Cross-cutting notes

- The platform is **explicitly not indexed**: `robots.txt` blocks all bots and `<meta name="robots" content="noindex, nofollow, ...">` reinforces it in HTML.
- Public pages use `Container.jsx` as the layout (applies i18n and dark mode) and `errorElement={<Error404 />}` in each router branch.
- The footer's branch/attribution is `Developed by Webtronick LLC © <year>` with a link to `https://webtronick.com`.
