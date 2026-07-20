---
title: Footer
tags: [barberlytics, website, components, feature]
updated: 2026-07-20
type: feature
---

# Footer

## Route
`internal` — `site/src/components/Footer.tsx` (Server Component, mounted in root layout)

## Functional

### Description
The global site footer, rendered once by the root layout on every route. Contains a
Google Maps embed, a navigation column with contact + socials, a **contact form**,
and an address/hours column.

### Flows
1. Full-width Google Maps embed (iframe) linking to directions for 14 South St,
   Morristown NJ.
2. Nav column: site links, phone/email, and social icons (YouTube, Facebook, Instagram).
3. **Contact form** (`#footer-form`) — name/email/phone/message; posts to
   `https://formsubmit.co/carpetag@gmail.com` (third-party form-to-email service).
   Hidden fields set the subject, disable captcha, and set `_next` redirect back to
   the homepage. This is the target of the [[Private Events]] "Inquire" CTA.
4. Address + weekly hours.

### Roles with access
Public visitor.

### Sub-features / actions
- Submit the contact form.
- Get directions; call/email; open socials.

## Technical

### Components
`site/src/components/Footer.tsx`. Static markup (no `"use client"`, no state).

### State & contexts
`—`

### Endpoints consumed
- `POST https://formsubmit.co/carpetag@gmail.com` — external form relay (not a
  first-party API).

### External dependencies
- `formsubmit.co` (contact form).
- Google Maps embed iframe.

### Implementation notes
- The contact form emails **`carpetag@gmail.com`**, which differs from the business
  email `highendbarbershop@gmail.com` used everywhere else — likely a
  developer/agency inbox. Flagged in [[99 - Backlog/Findings & Tech Debt]].
- Footer nav links "Blog" to `/#blog` (an anchor that does not exist on the home
  page), whereas the header links to `/blog`. Minor dead anchor.
- The map iframe has `pointerEvents: none`; the surrounding `<a>` provides the
  clickable "Get Directions" behavior.
