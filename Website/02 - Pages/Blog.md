---
title: Blog
tags: [barberlytics, website, pages, feature]
updated: 2026-07-20
type: feature
---

# Blog

## Route
- `/blog` — list/index (`site/src/app/blog/page.tsx`, client) + `blog/layout.tsx` (metadata).
- `/blog/[slug]` — article page (`site/src/app/blog/[slug]/page.tsx`, SSG Server Component).

## Functional

### Description
A grooming/culture blog backed by `site/src/data/blogPosts.ts` (**51 posts**, each
with `slug`, `title`, `date`, optional `dateModified`/`author`, `excerpt`,
`category`, and `content`). Categories: Beard Care, Hair Care, Grooming, Barbershop,
Shaving.

### The short-vs-long split
`blogPosts.ts` exports `SHORT_THRESHOLD = 600` and `isShortPost(post)` — a post
whose `content.length < 600` is a **short post**:
- **Short posts** do NOT get their own page; on `/blog` the card expands inline to
  show the full content when clicked.
- **Long posts** are links to `/blog/[slug]`, a full article page.

### Flows
1. `/blog` renders a category filter bar (`All` + 5 categories) and a grid of the
   first 9 posts (`POSTS_PER_PAGE = 9`).
2. Filtering by category resets the visible count; "Load More Posts" reveals 9 more.
3. Short-post card → expands inline ("Read more" / "Show less"). Long-post card →
   navigates to `/blog/[slug]`.
4. Article page: breadcrumb, header (category, title, author, date, optional updated
   date), body (content split on blank lines into paragraphs), a booking CTA aside,
   and up to 3 "Related Articles" (same category first, then filler from other
   categories).
5. Unknown slug → `notFound()`.

### Roles with access
Public visitor.

### Sub-features / actions
- Filter by category; paginate ("Load More").
- Expand short posts inline; open long posts.
- Book (`data-gz-book`) from the article CTA aside.

## Technical

### Components
- `site/src/app/blog/page.tsx` (list), `blog/[slug]/page.tsx` (article),
  `blog/layout.tsx` (list metadata).
- Data: `site/src/data/blogPosts.ts` (`BlogPost` interface, `default` export array,
  `SHORT_THRESHOLD`, `isShortPost`).
- [[Header]].

### State & contexts
List page: `activeCategory`, `visibleCount`, `expandedPost` (`useState`). Article
page: none (server-rendered; `generateStaticParams` over all slugs, `generateMetadata`).

### Endpoints consumed
`—`

### External dependencies
Growthzilla booking via `data-gz-book`.

### Implementation notes
- Article page injects `Article` + `BreadcrumbList` JSON-LD; `wordCount` and
  paragraphs are computed from `content`. Author defaults to "High End Barbershop".
- `sitemap.ts` includes every blog post (`lastModified = post.date`). Note that
  short posts are listed with a `/blog/[slug]` URL by the sitemap even though they
  are meant to render inline; their `[slug]` page still statically renders since
  `generateStaticParams` covers all posts.
