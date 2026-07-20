---
title: Architecture
tags: [barberlytics, website, overview, overview]
updated: 2026-07-20
type: overview
---

# Architecture

## Route
`internal`

## Functional

### Description
Next.js **App Router** site. The `site/src/app/` directory tree maps directly to
URLs. A single root layout supplies global chrome (footer + third-party scripts);
each route folder optionally supplies its own `layout.tsx` that carries only
per-route SEO `metadata`.

### Folder layout
```
site/src/
├── app/
│   ├── layout.tsx            # root layout: <html>, global metadata, JSON-LD, Footer, GrowthzillaScripts
│   ├── page.tsx              # "/" home (client)
│   ├── icon.tsx              # build-time favicon via next/og
│   ├── robots.ts             # robots.txt
│   ├── sitemap.ts            # sitemap.xml
│   ├── globals.css           # design tokens + all component styles
│   ├── about/                # page.tsx + layout.tsx (metadata)
│   ├── services/[slug]/      # dynamic service detail (SSG)   ← no /services index route
│   ├── blog/                 # page.tsx + layout.tsx
│   ├── blog/[slug]/          # dynamic blog article (SSG)
│   ├── careers/              # page.tsx + layout.tsx
│   ├── gift-cards/           # page.tsx + layout.tsx
│   ├── private-events/       # page.tsx + layout.tsx
│   └── thank-you/            # page.tsx (post-booking redirect target, noindex)
├── components/               # Header, Footer, GrowthzillaScripts, animation/decorative
├── data/blogPosts.ts         # 51 blog posts (content source)
└── lib/schema.ts             # centralized schema.org data builders
```

### RSC vs client components
- **Server Components (default):** the two dynamic routes `services/[slug]/page.tsx`
  and `blog/[slug]/page.tsx` (both `async`, use `generateStaticParams` +
  `generateMetadata`, and are statically generated), plus `robots.ts`,
  `sitemap.ts`, `icon.tsx`, and every route's `layout.tsx`.
- **Client Components (`"use client"`):** `page.tsx` (home), `about`, `blog`
  (list), `careers`, `gift-cards`, `private-events`, plus [[Header]] and all
  animation components. They opt in because they use `useState` / `useEffect`
  and/or render the interactive `Header`.
- `thank-you/page.tsx` is a Server Component (static content, no client hooks).

### Layouts & metadata pattern
- The **root layout** owns `<html lang="en">`, the viewport meta, two site-wide
  JSON-LD `<script>` blocks (`Barbershop` + `WebPage`/speakable), and mounts
  `<Footer />` and `<GrowthzillaScripts />` once for the whole app.
- Each section has a thin `layout.tsx` whose only job is to export a `metadata`
  object (title/description/keywords/canonical/openGraph). This is the standard
  way to attach metadata to a route whose `page.tsx` is a client component (a
  client component cannot itself export `metadata`).
- Dynamic routes skip the layout trick and export `generateMetadata()` directly
  from their Server-Component `page.tsx`.
- Additional per-page JSON-LD (FAQ, Video, Service, Article, JobPosting, etc.) is
  injected inline via `<script type="application/ld+json">`. See [[SEO & Metadata]].

## Technical

### Components
See [[03 - Components/_index]] for the component inventory.

### State & contexts
No global state, no React Context, no data-fetching library. State is local
`useState`/`useRef` per page. Content is static (imported TS modules and inline JSX).

### Endpoints consumed
`—` first-party. Growthzilla scripts call their own hosts client-side; see
[[Growthzilla Booking]].

### External dependencies
Next.js, React, framer-motion, gsap (declared). Growthzilla widgets at runtime.

### Implementation notes
- There is **no `/services` index route** — `services/[slug]` exists but the
  parent `/services` path is only used as an in-page anchor (`/#services`) on the
  home page. Header/Footer "Services" links point to `/#services`. See [[Services]].
- Every page mounts its own `<Header />`; there is no shared page-level layout
  beyond the root, so the header import is duplicated across page files.
- Unused components exist in `site/src/components/` (`HeroMetallicSpotlight`,
  `AnimatedLogo`, `WaveBackground`) — see [[99 - Backlog/Findings & Tech Debt]].
