---
title: Vault Guidelines
tags: [barberlytics, meta, guidelines, conventions]
updated: 2026-07-20
type: reference
---

# Barberlytics — Vault Structure Guidelines

Single source of truth for **how every knowledge area (vault) inside this Obsidian
memory is organized**. Read this before creating a new area or editing an existing
one. The goal: any Barberlytics project — Frontend, Booking Flow, Website, and future
Backend / Mobile — documents itself the **same way**, so navigation and maintenance
never depend on who wrote it.

Everything in this vault is written in **English** (content, folder names, filenames,
frontmatter). No exceptions.

---

## 1. The mental model

```
Barberlytics/                     ← the vault root
├── README.md                     ← vault home (MOC of all areas)
├── VAULT-GUIDELINES.md           ← this file
├── <Area>/                       ← one folder per project / product surface
│   ├── README.md                 ← area home (MOC of its domains)
│   ├── 00 - Index/
│   │   └── _TEMPLATE.md          ← copy this to start a new feature doc
│   ├── 01 - Overview/            ← numbered domain folder
│   │   ├── _index.md             ← domain index (lists its feature docs)
│   │   ├── Architecture.md       ← feature / topic doc
│   │   └── ...
│   ├── 02 - <Domain>/
│   │   ├── _index.md
│   │   └── <Feature>.md
│   └── 99 - Backlog/
│       └── Findings & Tech Debt.md
```

- **Area** = a project or product surface (`Frontend`, `Booking Flow`, `Website`).
  One top-level folder each.
- **Domain** = a cohesive slice of an area (Auth, Dashboard, Pages, Components…).
  A numbered folder `NN - Name/`.
- **Feature doc** = one `.md` per screen / page / component / topic. Functional and
  technical content live **together in the same file** (see §4).

---

## 2. Naming rules

| Item | Rule | Example |
|------|------|---------|
| Area folder | Title Case, English | `Booking Flow` |
| Domain folder | `NN - Name`, two-digit, English | `02 - Auth`, `13 - Marketing` |
| Reserved numbers | `00 - Index` (templates), `99 - Backlog` (tech debt) | — |
| Domain index | Always literally `_index.md` | `_index.md` |
| Template | Always literally `_TEMPLATE.md` in `00 - Index/` | `_TEMPLATE.md` |
| Feature doc | Human Title Case, English, no numbers | `OTP Verification.md` |
| Area home | Always `README.md` | `README.md` |

- Numbering leaves gaps intentionally: keep `01 - Overview` first, `99 - Backlog`
  last, and add new domains in between without renumbering everything.
- No emojis inside body content. Emojis are allowed only in high-level MOC tables
  (area/vault README) and callouts.

---

## 3. Frontmatter (required on every file)

Every `.md` — README, `_index.md`, template, and feature doc — starts with YAML:

```yaml
---
title: OTP Verification
tags: [barberlytics, frontend, auth, feature]
updated: 2026-07-20
type: feature
---
```

- `title` — human title, matches the H1.
- `tags` — always start with `barberlytics`, then the area slug, then the domain
  slug, then the `type`. Lowercase, kebab-case.
- `updated` — absolute date `YYYY-MM-DD`. Update it whenever you touch the file.
- `type` — one of: `moc` · `index` · `overview` · `feature` · `reference` ·
  `template`.

---

## 4. Feature doc schema

Copy `00 - Index/_TEMPLATE.md`. Functional first, technical second, in one file.
Never leave a section empty — write `—` if it does not apply.

```
# <Name>

## Route
`/path/here`  — or `internal` if not directly navigable.

## Functional
### Description
### Flows
### Roles with access
### Sub-features / actions

## Technical
### Components
### State & contexts
### Endpoints consumed        (verb + path table)
### External dependencies
### Implementation notes       (edge cases, tech debt, cross-links)
```

Conventions inside docs:

- Code paths are **relative to that area's repo** (e.g. `src/…`). Each area's README
  states its repo path.
- Endpoints annotated as `METHOD /api/segment/:param`; the real host/prefix lives in
  the area's env config, not in the path.
- Roles reference the canonical `app.profile` table (see the Frontend
  `User Profiles & Permissions` doc). Do not invent role names.
- Not-yet-built endpoints are marked `[BACKEND PENDING]` and also listed in
  `99 - Backlog`.
- Cross-link liberally with `[[wikilinks]]`. A link to a not-yet-written doc is fine —
  it flags future work.

---

## 5. Index files

**Area `README.md`** (`type: moc`): one-paragraph purpose, repo path, tech-stack
bullets, and a table mapping every domain (`NN`, folder, contents). It is the entry
point for the whole area.

**Domain `_index.md`** (`type: index`): one-paragraph domain purpose, a table listing
each feature (`Feature | Route | [[wikilink]]`), and a "Cross-cutting notes" section
for things shared by every doc in the domain.

**Vault `README.md`** (root, `type: moc`): lists all areas, their status, and links to
each area README. Kept in sync whenever an area is added or restructured.

---

## 6. Adding a new area (checklist)

1. Create `Area/` with `README.md` (frontmatter `type: moc`).
2. Copy an existing `00 - Index/_TEMPLATE.md` into it.
3. Create `01 - Overview/` with `_index.md` and at least `Architecture.md` +
   `Tech Stack.md`.
4. Add numbered domain folders as the area grows; each gets an `_index.md`.
5. Add a `99 - Backlog/Findings & Tech Debt.md`.
6. Register the area in the vault root `README.md` table.
7. Everything in English, every file with frontmatter.

## 7. Maintenance rules

- Ship a feature in code → create/update its feature doc in the matching domain.
- Find a bug / debt → append it to that area's `99 - Backlog`.
- Change architecture, endpoints, or roles → update the Overview doc first; derived
  docs follow.
- Restructure or add an area → update this file's version history is not required, but
  **do** update the vault root `README.md`.

---

*Canonical example to imitate: the `Frontend/` area. When in doubt, copy how it is
organized.*
