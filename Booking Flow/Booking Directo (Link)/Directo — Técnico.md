---
title: Booking Directo (Link) — Técnico
tags: [barberlytics, booking-flow, directo, link, tecnico]
updated: 2026-07-18
---

# Booking Directo (Link) — Técnico

[[Booking Flow (Índice)|← Índice]] · Funcional: [[Directo — Funcional]]

## Archivo

`src/routes/book.$code.tsx` (~116 líneas). Ruta TanStack: `createFileRoute("/book/$code")`.

Define `head()` con `<title>` y metas de viewport móvil (`maximum-scale=1`, `viewport-fit=cover`, `apple-mobile-web-app-capable`).

## Decodificación del code

```ts
function decodeCode(code): string | null {
  const b64 = code.replace(/-/g,"+").replace(/_/g,"/");
  const padded = b64 + "==".slice(0, (4 - (b64.length % 4)) % 4);
  return atob(padded);   // → UUID
}
```
Complemento de `encodeBookingCode(uuid)` (base64url) de [[Referencia - Capa de Servicios API|barberlytics.ts]].

## Lógica de la página (`BookPage`)

1. `const uuid = useMemo(() => decodeCode(code), [code])`.
2. `utm` = `readUtmFromUrl()` con fallback `direct_link` / `link`.
3. **Validación de formato UUID** con regex `^[0-9a-f]{8}-…$`. Si falla → pantalla "Invalid booking link".
4. **Verificación del negocio**: query
   ```ts
   config = { uuid, profile: "8" }
   useQuery(["bl-session", uuid], () => authenticate(config), { staleTime: 30min, retry: false })
   ```
   - `isLoading` → spinner.
   - `isError || !data` → "Booking unavailable".
5. Estado local `closed` (post-reserva) → pantalla "Thank you!" + "Book another appointment" (resetea `closed`).
6. Render normal:
   ```tsx
   <BookingFlow configOverride={config} utmParams={utm} />
   ```
   dentro de una tarjeta `maxWidth: 440, height: min(900px, 92dvh)`.

## Props al núcleo

| Prop | Valor |
|---|---|
| `configOverride` | `{ uuid, profile: "8" }` decodificado del link |
| `utmParams` | `{ utm_source:"direct_link", utm_medium:"link", … }` |
| `onClose` / `initialPhone` / `onBooked` | **no** se pasan (sin X, sin pre-teléfono, sin callback) |

> Nota: la pantalla "Thank you" propia de esta ruta convive con el `step:"done"` interno del núcleo; el usuario ve el `done` del flujo y el reset lo maneja el propio `BookingFlow`. `closed` es un extra de la página.

## Servicios que consume

- `authenticate` (validación/JWT) — [[Referencia - Capa de Servicios API]] grupo A.
- Todo lo demás lo consume internamente el [[Núcleo Compartido]].

## Config fija

`profile: "8"` **hardcoded** en la ruta. Si un negocio usara otro profile, habría que parametrizarlo.
