---
title: SEO & Metadata
tags: [barberlytics, website, overview, overview]
updated: 2026-07-20
type: overview
---

# SEO & Metadata

## Route
`internal`

## Functional

### Description
SEO is a first-class concern on this site (heavy focus on local search + GEO/AEO —
"generative engine optimization" for AI answer engines). It combines Next.js
`Metadata` objects, a centralized structured-data module, per-page JSON-LD, and
explicit AI-crawler allowances.

### Root metadata (`site/src/app/layout.tsx`)
- `metadataBase: https://highendbarbershop.com`, canonical `/`, title, description,
  keywords, authors, OpenGraph, Twitter card, `robots: { index, follow }`.
- Two site-wide JSON-LD blocks:
  - **`Barbershop`** — the full local-business graph, assembled from
    `site/src/lib/schema.ts` (address, geo, hours, services catalog, reviews,
    employees, area served, `aggregateRating` 4.7 / 710 reviews, `sameAs` socials,
    `contactPoint`, amenities, `knowsAbout`).
  - **`WebPage` + `SpeakableSpecification`** — speakable CSS selectors for voice assistants.

### `site/src/lib/schema.ts`
Pure-TS (no React) module exporting `BUSINESS_INFO` and builders:
`buildOpeningHoursSpec`, `buildServices` (OfferCatalog of 6 services with prices),
`buildReviews` (5 reviews), `buildEmployees` (Jeison, Joel, Doris, Geo),
`buildAreaServed` (25 km GeoCircle around Morristown). This is the single source
of truth for business facts reused by the root JSON-LD.

### Per-route metadata & JSON-LD
- **Section `layout.tsx`** files (about, blog, careers, gift-cards, private-events)
  export a `metadata` object each (title/description/keywords/canonical/OG).
- **Dynamic routes** export `generateMetadata()` (`services/[slug]`, `blog/[slug]`).
- **Inline JSON-LD** per page: Home → `FAQPage` + `VideoObject`; About → `AboutPage`;
  Services detail → `Service` + `BreadcrumbList`; Blog article → `Article` +
  `BreadcrumbList`; Careers → `JobPosting`; Gift Cards → `OfferCatalog`;
  Private Events → `EventVenue`.

### Crawling
- `site/src/app/robots.ts` — allows `/`, disallows `/api/`, and explicitly allows
  AI crawlers: `GPTBot`, `OAI-SearchBot`, `ClaudeBot`, `PerplexityBot`,
  `Google-Extended`, `Amazonbot`, `Bingbot`. Points to `sitemap.xml`.
- `site/src/app/sitemap.ts` — home + about + blog + careers + gift-cards +
  private-events, then one entry per blog post (built from `blogPosts`).
- `site/src/app/icon.tsx` — reads `public/favicon-source.png` and returns a 256×256
  PNG via `next/og` `ImageResponse` (build-time favicon).

### `thank-you` is noindex
`thank-you/page.tsx` metadata sets `robots: { index: false, follow: false }` — it
is a post-booking landing target, not an SEO page. See [[Thank You]].

## Technical

### Components
`site/src/lib/schema.ts`, `robots.ts`, `sitemap.ts`, `icon.tsx`, all `layout.tsx`.

### State & contexts
`—`

### Endpoints consumed
`—`

### External dependencies
`next/og` (icon), Google (maps/reviews links referenced in schema `sameAs`).

### Implementation notes
- **`sitemap.ts` omits the 6 `/services/[slug]` detail pages** — a real SEO gap
  (those pages have full metadata + schema but are not in the sitemap). Flagged in
  [[99 - Backlog/Findings & Tech Debt]].
- `robots.ts` disallows `/api/` although the site has no `app/api` routes (harmless).
- `aggregateRating` (4.7 / 710) and the 5 named reviews are hardcoded in
  `schema.ts` / `layout.tsx`; they must be maintained by hand.
