---
title: Booking Directo (Link) — Funcional
tags: [barberlytics, booking-flow, directo, link, funcional]
updated: 2026-07-18
---

# Booking Directo (Link) — Funcional

[[Booking Flow (Índice)|← Índice]] · Técnico: [[Directo — Técnico]]

## Qué es

Una **página de reserva independiente** accesible por un link `/book/{code}`, pensada para compartir por WhatsApp, Instagram bio, QR, email, etc. No se embebe en la web del negocio: **es** la página. Sirve el mismo [[Núcleo Compartido|flujo de reserva]] dentro de una tarjeta centrada full-screen.

El `{code}` es el `company_script` del negocio codificado en base64url, así el link identifica al negocio sin exponer el UUID crudo.

## Flujo del usuario

1. Abre `/book/{code}`.
2. La página **valida** el link:
   - Code inválido → pantalla **"Invalid booking link"**.
   - Negocio no acepta reservas online → **"Booking unavailable"**.
   - Cargando → spinner.
3. Si es válido, se muestra el [[Núcleo Compartido|BookingFlow]] completo (phone → … → done) en una tarjeta de 440px centrada.
4. Al confirmar, aparece una pantalla propia de agradecimiento **"Thank you! Your booking has been confirmed"** con botón **"Book another appointment"** (reinicia el flujo).

## Diferencias con las otras superficies

- Es la superficie **más simple**: no hay login de staff ni gestión de citas, sólo reservar.
- El teléfono **no** viene pre-cargado (a diferencia del kiosco): el cliente se identifica dentro del flujo.
- Origen de tracking: `utm_source: "direct_link", utm_medium: "link"` (o los UTM que traiga la URL).

## Idiomas

Detecta ES/EN por navegador (heredado del `LangProvider` global del sitio).
