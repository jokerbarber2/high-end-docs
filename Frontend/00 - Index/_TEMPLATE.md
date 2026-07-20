---
title: "[Feature name]"
tags: [barberlytics, frontend, index, template]
updated: 2026-07-20
type: template
---
# [Feature name]

> Copy this file, rename it, and replace the `TODO`s with real content. Do not leave empty sections: if something does not apply, write `—`.

## Route

`/route/here` — (or `internal`, if not directly navigable)

## Functional

### Description
What this screen / feature does in 2-4 lines. What problem does it solve for the barbershop?

### Flows
1. Step 1 of the happy path (what the user sees, what they do).
2. Step 2.
3. …

**Alternative flows / edge cases**
- Case X: what happens.
- Case Y: what happens.

### Roles with access
> Real profiles (per `DropdownProfile.jsx#returnProfileLabel`, see [[User Profiles & Permissions]]):
- **Superuser** (profile 1) — yes / no
- **Company** (profile 2) — yes / no
- **Business / Owner** (profile 3) — yes / no
- **Manager** (profile 4) — yes / no
- **Barber Commission** (profile 5) — yes / no
- **Barber Rent** (profile 6) — yes / no
- **Front Desk** (profile 7) — yes / no

### Sub-features / actions
- Action 1 (button / gesture → effect).
- Action 2.

---

## Technical

### Components
- `src/components/…/File.jsx` — responsibility.
- `src/components/…/Sub.jsx` — responsibility.

### State & contexts
- Relevant local state (`useState`, `useReducer`).
- Contexts consumed: `AppContext`, `LoaderContext`, `CalendarContext` — what for.
- Custom hooks (`useFetch`, `useOnboarding`, `useCalendarUpdate`, etc.).

### Endpoints consumed
| Verb | Path | When | Notes |
|-------|------|--------|-------|
| GET   | `/api/xxx` | On mount | … |
| POST  | `/api/xxx` | On save | … |

### External dependencies
- Libraries (Recharts, MUI, moment-timezone, SweetAlert2, toastify, Firebase, etc.).
- External services (Firebase Auth, payment gateways, etc.).

### Implementation notes
- Known edge cases.
- Technical debt / TODOs.
- Cross-links: [[other-feature]].
