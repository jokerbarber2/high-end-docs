---
title: "01 - Overview"
tags: [barberlytics, website, overview, index]
updated: 2026-07-20
type: index
---

# 01 - Overview

Cross-cutting foundation for the High End Barbershop marketing site: how the App
Router is structured, the stack and build/deploy setup, the design system and
animations, and the heavy SEO/structured-data layer.

## Index

| Doc | Topic |
|-----|-------|
| [[Architecture]] | App Router layout, RSC vs client components, per-route layouts & metadata |
| [[Tech Stack]] | Dependencies, scripts, build & deploy (Vercel) |
| [[Design System & Animations]] | Tokens, fonts, framer-motion / rAF / canvas animations |
| [[SEO & Metadata]] | Root + per-route metadata, `schema.ts` JSON-LD, `robots.ts`, `sitemap.ts`, `icon.tsx` |

## Cross-cutting notes

- One shared root layout (`site/src/app/layout.tsx`) wraps every route with the
  global [[Footer]] and [[Growthzilla Scripts]]. Each page renders its own
  [[Header]] individually (the header is not in the root layout).
- Almost every page component is a client component (`"use client"`) because it
  renders the interactive `Header`; the two dynamic routes (`services/[slug]`,
  `blog/[slug]`) are Server Components that use `generateStaticParams`.
- The site is dark-theme only; there is no light mode or theme toggle.
