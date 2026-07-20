---
title: Findings & Tech Debt
tags: [barberlytics, website, backlog, feature]
updated: 2026-07-20
type: feature
---

# Findings & Tech Debt

Consolidated issues found while documenting the Website area. Source repo:
`~/Documents/Proyects/barberlytics/website/Highend-Barbershop-` (app in `site/`).

## Dead / unused code

- `site/src/components/HeroMetallicSpotlight.tsx` — never imported by any page. The
  live home hero is a `<video>`, not this component.
- `site/src/components/AnimatedLogo.tsx` — never imported. The live logo is `/logo.png`.
- `site/src/components/WaveBackground.tsx` — only imported by the unused
  `HeroMetallicSpotlight`, so effectively dead.
- `gsap` is a declared dependency in `package.json` but **not imported anywhere**.
  Animation is actually done with framer-motion, `requestAnimationFrame`, canvas, and CSS.

## SEO gaps

- `site/src/app/sitemap.ts` **omits all 6 `/services/[slug]` detail pages**, even though
  they ship full metadata + JSON-LD.
- `site/src/app/robots.ts` disallows `/api/`, but there is no `app/api` route.

## Hardcoded IDs / external references

- Growthzilla `businessId c4f7c0d3-9bde-44bf-97b1-617296f19bf4`, gift-card code `KBB`,
  pay code `BIZ-FQ6E`, and name `HIGH END BARBERSHOP - MORRISTOWN` are inline in
  `GrowthzillaScripts.tsx` (pay code + name are duplicated on the Gift Cards page). No
  env vars.
- Footer contact form POSTs to `https://formsubmit.co/carpetag@gmail.com` — a different
  inbox than the business email `highendbarbershop@gmail.com` used elsewhere (likely an
  agency inbox). Worth confirming this is intended.
- `aggregateRating` 4.7 / 710 and 5 named reviews are hardcoded in `layout.tsx` /
  `lib/schema.ts`.

## Inconsistencies / minor bugs

- Footer links "Blog" to `/#blog` (a home anchor that does not exist); the header
  correctly uses `/blog`.
- The Buy Now / Pay widget is `init`-ed twice (on script load and again on each Buy Now
  click) — redundant but harmless.
- Service copy is duplicated in 3 places (home modal, detail pages, `schema.ts`); FAQ text
  is duplicated between the visible `faqData` and the `FAQPage` JSON-LD — must be kept in
  sync by hand.
- Home service cards open an in-page modal, while the header dropdown links to
  `/services/[slug]` — two UX paths to the same content.
- There is no `/services` index route; the services overview is the home `#services`
  section. Nav uses plain `<a>` tags (full reloads) instead of `next/link`.

## Structural facts to remember

- Stack is **Next.js 16 / React 19** (dark-theme only). Fonts: Manrope + Playfair Display
  via Google Fonts `@import`.
- Blog is backed by `site/src/data/blogPosts.ts` (**51 posts**) with a
  `SHORT_THRESHOLD = 600` split: short posts expand inline on `/blog`; long posts get
  `/blog/[slug]` pages.
- Booking retry polls up to ~10s (40 × 250ms); `bookingCallback` hard-redirects to
  `/thank-you` (noindexed). See [[Growthzilla Scripts]] and [[Growthzilla Booking]].
