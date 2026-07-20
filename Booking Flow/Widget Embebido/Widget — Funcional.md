---
title: Widget Embebido — Funcional
tags: [barberlytics, booking-flow, widget, embed, funcional]
updated: 2026-07-18
---

# Widget Embebido — Funcional

[[Booking Flow (Índice)|← Índice]] · Técnico: [[Widget — Técnico]]

## Qué es

El widget embebible es la **versión autocontenida** del sistema de reservas que un negocio inserta en su propia web con un único `<script>`. No requiere instalar dependencias: empaqueta React, React Query y todo el flujo en un solo `.js`. Vive en `widget-embed/`.

Distribuye **dos productos** en el mismo bundle:
1. **Booking** — el flujo de reserva completo ([[Núcleo Compartido]]).
2. **Appointments** — el portal de gestión de citas ([[Admin — Funcional]]).

## Cómo lo integra un negocio

Pega un `<script>` una vez y uno o más `<div>` con atributos `data-*`:

```html
<div data-bl-widget="booking"
     data-uuid="a3907398-…"
     data-profile="8"
     data-timezone="America/Bogota"
     data-mode="floating"
     data-accent="#F0B669"
     data-primary="#3165CC"></div>

<script src="https://cdn.barberlytics.com/widgets/v1/barberlytics-widgets.js" async></script>
```

### Atributos `data-*`

| Atributo | Obligatorio | Descripción |
|---|---|---|
| `data-bl-widget` | ✅ | `"booking"` o `"appointments"`. |
| `data-uuid` | ✅ | `company_script` del negocio. |
| `data-profile` | ✅ | perfil (ej. `"8"`). |
| `data-timezone` | — | IANA tz (def. `America/Bogota`). |
| `data-mode` | — | `"floating"` o `"inline"` (def. floating). |
| `data-accent` | — | color hex del acento/dorado. |
| `data-primary` | — | color hex del primario/azul. |
| `data-home-url` | — | URL "Home"/"New booking" (appointments). |

## Modos de presentación

- **Floating** (`BookingWidget`): botón fijo "Book now" abajo-derecha. Al pulsar, un drawer de 420px (95vw en móvil) entra deslizando desde la derecha con overlay. Se desmonta tras la animación de cierre (~320ms).
- **Inline** (`BookingDesktop`): tarjeta centrada de dos columnas (panel oscuro con copy + trust badges a la izquierda, flujo a la derecha), renderizada dentro del `<div>`.

## Personalización visual

`data-accent` y `data-primary` se traducen a variables CSS (`--bl-primary-yellow-1`, `--bl-primary-blue-1`) scoped al widget, así el negocio pinta el widget con su marca sin tocar código.

## Requisitos del sitio anfitrión

- **HTTPS** obligatorio (fuentes + fetch).
- **CSP** (si aplica): permitir `script-src` del CDN, `connect-src https://appd.barberlytics.com`, `style-src 'unsafe-inline'`, `font-src https://fonts.gstatic.com`, `img-src https:`.
- No poner `transform`/`filter` en `<body>` (rompería el `position: fixed` del botón flotante).

## Idiomas

Detecta el idioma del navegador (ES/EN) automáticamente. Ver [[00 - Arquitectura General]] §5.
