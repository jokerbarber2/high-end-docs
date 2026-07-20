---
title: Direct Link
tags: [barberlytics, booking-flow, blocks, feature]
updated: 2026-07-20
type: feature
---

# Direct Link

[[README|← Index]] · [[Shared Core]]

## Route

`/book/{code}` — where `{code}` is the business `company_script` encoded in base64url.

## Functional

### Description

A **standalone booking page** accessible via a `/book/{code}` link, meant to be shared over WhatsApp, Instagram bio, QR, email, etc. It is not embedded in the business website: it **is** the page. It serves the same [[Shared Core|booking flow]] inside a full-screen centered card.

The `{code}` is the business `company_script` encoded in base64url, so the link identifies the business without exposing the raw UUID.

### Flows

1. Open `/book/{code}`.
2. The page **validates** the link:
   - Invalid code → **"Invalid booking link"** screen.
   - Business does not accept online bookings → **"Booking unavailable"**.
   - Loading → spinner.
3. If valid, the full [[Shared Core|BookingFlow]] is shown (phone → … → done) in a 440px centered card.
4. On confirmation, its own thank-you screen appears — **"Thank you! Your booking has been confirmed"** with a **"Book another appointment"** button (restarts the flow).

**Differences from the other surfaces**
- It is the **simplest** surface: no staff login, no appointment management, only booking.
- The phone is **not** pre-loaded (unlike the kiosk): the customer identifies themselves inside the flow.
- Tracking origin: `utm_source: "direct_link", utm_medium: "link"` (or whatever UTMs the URL carries).

**Languages** — detects ES/EN by browser (inherited from the site's global `LangProvider`).

### Roles with access

No end-user login. The `/book/{code}` route builds `config = { uuid, profile: "8" }` from the decoded link and calls `authenticate(config)` — i.e. it authenticates **as the business**, not the customer. Anyone with the link can book; there is no customer or staff authentication step. (Source: `src/routes/book.$code.tsx`.)

### Sub-features / actions

- **Book another appointment** — button on the thank-you screen; resets the page `closed` state to start a fresh booking.

---

## Technical

### Components

`src/routes/book.$code.tsx` (~116 lines). TanStack route: `createFileRoute("/book/$code")`.

Defines `head()` with a `<title>` and mobile viewport metas (`maximum-scale=1`, `viewport-fit=cover`, `apple-mobile-web-app-capable`).

Page render (`BookPage`):
```tsx
<BookingFlow configOverride={config} utmParams={utm} />
```
inside a card `maxWidth: 440, height: min(900px, 92dvh)`.

### State & contexts

Page logic (`BookPage`):
1. `const uuid = useMemo(() => decodeCode(code), [code])`.
2. `utm` = `readUtmFromUrl()` with fallback `direct_link` / `link`.
3. **UUID format validation** with regex `^[0-9a-f]{8}-…$`. On failure → "Invalid booking link" screen.
4. **Business verification**: query
   ```ts
   config = { uuid, profile: "8" }
   useQuery(["bl-session", uuid], () => authenticate(config), { staleTime: 30min, retry: false })
   ```
   - `isLoading` → spinner.
   - `isError || !data` → "Booking unavailable".
5. Local state `closed` (post-booking) → "Thank you!" screen + "Book another appointment" (resets `closed`).

**Code decoding**
```ts
function decodeCode(code): string | null {
  const b64 = code.replace(/-/g,"+").replace(/_/g,"/");
  const padded = b64 + "==".slice(0, (4 - (b64.length % 4)) % 4);
  return atob(padded);   // → UUID
}
```
Complement of `encodeBookingCode(uuid)` (base64url) in [[API Services Layer|barberlytics.ts]].

**Props to the core**

| Prop | Value |
|---|---|
| `configOverride` | `{ uuid, profile: "8" }` decoded from the link |
| `utmParams` | `{ utm_source:"direct_link", utm_medium:"link", … }` |
| `onClose` / `initialPhone` / `onBooked` | **not** passed (no X, no pre-phone, no callback) |

### Endpoints consumed

- `authenticate` (validation/JWT) — [[API Services Layer]] group A.
- Everything else is consumed internally by the [[Shared Core]].

### External dependencies

- TanStack Router (`createFileRoute`).
- Browser `atob` for base64url decoding.

### Implementation notes

- The route's own "Thank you" screen coexists with the core's internal `step:"done"`; the user sees the flow's `done` and the reset is handled by `BookingFlow` itself. `closed` is a page-level extra.
- **Fixed config:** `profile: "8"` is **hardcoded** in the route. If a business used another profile, it would have to be parameterized.
