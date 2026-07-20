---
title: Careers
tags: [barberlytics, website, pages, feature]
updated: 2026-07-20
type: feature
---

# Careers

## Route
`/careers` — `site/src/app/careers/page.tsx` (client) + `careers/layout.tsx` (metadata)

## Functional

### Description
"Now Hiring" recruitment page for licensed barbers. Static marketing content
listing culture perks, shop benefits, valued attributes, requirements, earning
ranges, and contact methods. Linked from the header/footer as "Now Hiring!".

### Flows
1. Hero ("NOW HIRING!") over decorative background images.
2. Intro + three list blocks (culture perks, shop benefits, personal attributes as tags).
3. "Interested in joining us?" narrative + two earnings cards ($65K–$70K first year,
   $90K–$170K established).
4. Requirements list.
5. Contact CTA grid: email (`mailto:`), text (`sms:+19732231786`), call the shop
   (`tel:+19737341771`).

### Roles with access
Public visitor (prospective barber).

### Sub-features / actions
- Contact via email / SMS / phone links. No form, no booking CTA on this page.

## Technical

### Components
- `site/src/app/careers/page.tsx`, `careers/layout.tsx`.
- [[Header]], `next/image` (decorative background).

### State & contexts
`—` (content is local `const` arrays rendered to lists; no interactive state).

### Endpoints consumed
`—`

### External dependencies
`—` (mailto/sms/tel links only).

### Implementation notes
- Injects `JobPosting` JSON-LD (salary `55000–170000`/YEAR, employment type
  FULL_TIME, NJ license qualification, O*NET code `39-5011.00`, `validThrough`
  `2026-12-31`).
- Note the two phone numbers: the shop line `973-734-1771` and a separate
  hiring/text line `973-223-1786`.
