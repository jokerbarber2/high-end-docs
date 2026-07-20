---
title: Services
tags: [barberlytics, website, pages, feature]
updated: 2026-07-20
type: feature
---

# Services

## Route
- `/#services` — services overview (a section of the home page, [[Home]]).
- `/services/[slug]` — per-service detail page (`site/src/app/services/[slug]/page.tsx`, SSG Server Component).

There is **no `/services` index route.**

## Functional

### Description
Six premium grooming services. The overview grid lives on the home page; each
service also has a dedicated, SEO-optimized detail page generated statically from a
hardcoded `services` record.

The 6 slugs (from `generateStaticParams`):
`executive-service`, `high-end-service`, `classic-haircut`, `childrens-haircut`,
`traditional-shave`, `beard-trim`.

### Flows
1. From the [[Header]] "Services" dropdown (or a service link elsewhere), the
   visitor opens `/services/<slug>`.
2. The detail page renders: breadcrumb, hero (title, tagline, price, duration,
   `Book This Service` CTA, hero image), a "What to Expect" description, a
   "Service Includes" highlights list with a secondary book CTA, and an "Explore
   More Services" grid linking to the other 5 slugs.
3. Unknown slug → `notFound()` (404).
4. On the home page, the service *cards* instead open an in-page modal ([[Home]]).

### Roles with access
Public visitor.

### Sub-features / actions
- Book (`data-gz-book`) — two CTAs per detail page.
- Navigate between service detail pages via the "More Services" grid.

## Technical

### Components
- `site/src/app/services/[slug]/page.tsx` — Server Component; `generateStaticParams`,
  `generateMetadata` (per-service title/description/keywords/canonical/OG), `notFound`.
- `next/image`, [[Header]].
- The home services grid + modal live in `site/src/app/page.tsx` ([[Home]]).

### State & contexts
Detail page: none (server-rendered). Home grid modal: `selectedService` state in `page.tsx`.

### Endpoints consumed
`—`

### External dependencies
Growthzilla booking via `data-gz-book`.

### Implementation notes
- All service data (title, tagline, price, duration, image, description paragraphs,
  highlights, and the meta/keywords) is a hardcoded `services` record in the page file.
- Each detail page injects `Service` + `BreadcrumbList` JSON-LD; `price` is derived
  by stripping non-numeric chars from the display price.
- **These detail pages are NOT in `sitemap.ts`** — see [[SEO & Metadata]] and
  [[99 - Backlog/Findings & Tech Debt]].
- Service copy is duplicated across three places: the home modal (`page.tsx`), the
  detail pages (`[slug]/page.tsx`), and the schema catalog (`lib/schema.ts`).
