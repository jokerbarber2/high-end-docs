---
title: "02 - Pages"
tags: [barberlytics, website, pages, index]
updated: 2026-07-20
type: index
---

# 02 - Pages

Every routable page of the marketing site. All are static marketing content whose
call-to-action funnels into the Growthzilla booking widget via `[data-gz-book]`
(see [[Growthzilla Scripts]] / [[Growthzilla Booking]]).

## Index

| Feature | Route | Doc |
|---------|-------|-----|
| Home | `/` | [[Home]] |
| About | `/about` | [[About]] |
| Services | `/#services` + `/services/[slug]` | [[Services]] |
| Blog | `/blog` + `/blog/[slug]` | [[Blog]] |
| Careers | `/careers` | [[Careers]] |
| Gift Cards | `/gift-cards` | [[Gift Cards]] |
| Private Events | `/private-events` | [[Private Events]] |
| Thank You | `/thank-you` | [[Thank You]] |

## Cross-cutting notes

- There is **no standalone `/services` index route** — the services *overview* is
  the `#services` section of the home page; only per-service detail pages live at
  `/services/[slug]`. See [[Services]].
- Every page renders its own [[Header]]; [[Footer]] and [[Growthzilla Scripts]]
  come from the root layout.
- The primary CTA everywhere is a `Book Appointment` link/button carrying the
  `data-gz-book` attribute, which the global click delegation opens as the
  Growthzilla booking modal.
- Booking success redirects the browser to `/thank-you` ([[Thank You]]).
