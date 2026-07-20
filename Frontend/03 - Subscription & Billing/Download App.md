# Download App

## Ruta

`/download-app`

## Funcional

### Descripción
Última pantalla del onboarding de compra. Invita al usuario a descargar la app móvil (App Store / Play Store) o iniciar sesión desde la web. Es puramente informativa.

### Flujos
1. Se llega desde [[Buy Subscription]] (flujo free) o desde [[Payment Approved]].
2. Se muestra el `Steps` con los pasos 1 y 2 completados y el step 3 (Download App) activo.
3. Botón "Login" → `/` (home autenticado).
4. Enlaces a App Store y Play Store abren la ficha (URLs placeholder actuales — ver notas).
5. Link inferior a `https://www.barbelytics.com`.

**Flujos alternativos / edge cases**
- Cambio de idioma ES/EN.
- No hay guard — cualquiera puede aterrizar por URL directa.

### Roles con acceso
- Público (finaliza onboarding de compra) — sí

### Sub-funcionalidades / acciones
- Descargar app en tiendas.
- Ir al login web.
- Cambio de idioma.

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| —     | —    | —      | Pantalla informativa; no hace requests. |

---

## Técnico

### Componentes
- `src/components/pages/Subscriptions/DownloadAppScreen.jsx` — pantalla completa.
- `src/components/Migrar/componentes/steps/Steps` — indicador de pasos.
- `ButtonPrimary`.
- Assets: `src/assets/img/EN - appStore.jpg`, `src/assets/img/EN - playStore.jpg`.

### Estado y contextos
- `useState`: `loader` (nunca cambia), `language`, `stepPosition`.
- `useTranslation`.

### Dependencias externas
- `react-i18next`, MUI.

### Notas de implementación
- **Deuda técnica / TODO**: URLs de las tiendas son placeholders (`apps.apple.com/app/idXXXXXXXXX` y `play.google.com/.../com.tuapp`). **[verificar]** URLs oficiales antes de release.
- **Bug de texto**: el link inferior apunta a `https://www.barbelytics.com` (falta la `r` — dominio equivocado).
- Las imágenes son únicas para inglés (`EN - appStore.jpg` / `EN - playStore.jpg`); no hay variante ES.
- Enlaces cruzados: [[Payment Approved]], [[Buy Subscription]], [[Login]].
