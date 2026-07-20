---
title: "Barberlytics — Website (High End Barbershop)"
tags: [barberlytics, website, moc]
updated: 2026-07-20
type: moc
---

# Barberlytics — Website (High End Barbershop)

Functional and technical documentation for the **public marketing website** of
*High End Barbershop* (Morristown, NJ) — a Barberlytics customer site. It is a
Next.js App Router site whose sole conversion goal is to drive visitors into the
externally-hosted **Growthzilla** booking widget.

- Repository: `~/Documents/Proyects/barberlytics/website/Highend-Barbershop-`
- Application code lives under `site/` (paths in these docs are relative to it, e.g. `site/src/app/...`).
- Live domain: `https://highendbarbershop.com`

## Stack

- **Next.js 16** (App Router) with **React 19** — React Server Components by default; interactive pages opt in with `"use client"`.
- **framer-motion** — declarative animation ([[Scissors Animations]]).
- **gsap** — listed as a dependency; animation in the current codebase is driven by framer-motion, `requestAnimationFrame`, and CSS (no direct GSAP import found).
- **Tailwind CSS v4** (`@tailwindcss/postcss`) alongside a large hand-written `globals.css` (design tokens + component classes).
- **Growthzilla** external widgets for all commerce: booking, gift-card balance, buy-now/pay ([[Growthzilla Scripts]]).
- **Vercel** deploy; favicon rendered at build time by `site/src/app/icon.tsx` via `next/og`.
- Fonts loaded from Google Fonts in `globals.css`: **Manrope** (body) + **Playfair Display** (headings). Dark theme only.

## How this vault area is organized

Each numbered folder groups a domain. Inside, an `_index.md` lists the domain's
docs, followed by one file per page / component / integration. Feature docs
follow the canonical schema (Route → Functional → Technical). See
[[00 - Index/_TEMPLATE|_TEMPLATE]].

## Domain map

| # | Folder | Contents |
|---|--------|----------|
| 01 | [[01 - Overview/_index\|Overview]] | Architecture, tech stack, design system & animations, SEO & metadata |
| 02 | [[02 - Pages/_index\|Pages]] | Home, About, Services, Blog, Careers, Gift Cards, Private Events, Thank You |
| 03 | [[03 - Components/_index\|Components]] | Header, Footer, Growthzilla Scripts, animation & decorative components |
| 04 | [[04 - Integrations/_index\|Integrations]] | Growthzilla Booking, Gift Card Widget, Buy Now / Pay Widget |
| 99 | [[99 - Backlog/Findings & Tech Debt\|Backlog]] | Findings, dead code, tech debt, hardcoded IDs |

## Conventions

- Code paths are relative to the repo, prefixed `site/` (e.g. `site/src/components/Header.tsx`).
- This is a public marketing site — the only "role" is **Public visitor**. There is no auth, no login, and no first-party backend/API.
- All transactional behavior (booking, gift-card purchase/balance) is delegated to Growthzilla third-party scripts. "Endpoints consumed" is therefore usually `—`.
- Hardcoded external IDs (Growthzilla `businessId`, gift-card code, pay code) are documented in [[Growthzilla Scripts]] and [[99 - Backlog/Findings & Tech Debt]].
