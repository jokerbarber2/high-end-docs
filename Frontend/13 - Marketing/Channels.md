# Channels

## Ruta

`interno` — no es una pantalla navegable; los canales se muestran como visualización en el dashboard y como parámetros UTM en `Online Booking`.

## Funcional

### Descripción
"Canales digitales" es la clasificación de origen de reservas que Barberlytics reporta en el dashboard. Actualmente los canales soportados son `Google`, `Facebook`, `Instagram`, `TikTok`, `WhatsApp` y `direct` (tráfico directo). La atribución se hace por **parámetros UTM** que el owner pega en el link público de reserva; no hay integración de OAuth ni API con ninguna plataforma social.

### Flujos
1. El owner entra a `/online-booking` y copia el link público (`company_booking_link`).
2. En la sección "UTM tracking" ingresa `utm_source`, `utm_medium`, `utm_campaign`.
3. La UI concatena los parámetros al link: `?utm_source=facebook&utm_medium=cpc&utm_campaign=black_friday`.
4. Ese link se publica en la campaña externa (Meta Ads, Google Ads, story, etc.).
5. Cuando un cliente reserva desde ese link, el backend guarda el `channel` en la reserva.
6. El dashboard (`Home.jsx`) muestra:
   - `dataDash.digitalChannels.channels` — total de reservas por canal.
   - `dataDash.conversionByChannel.channels` — tasa de conversión por canal.
   - `dataDash.campaignPerformance.campaigns` — desempeño por campaña.

**Flujos alternativos / edge cases**
- `channel === 'direct'` cuando la reserva no trae UTM. En el dashboard se traduce como `t("dashboard.direct")`.
- Si un canal no aparece en la respuesta del backend, simplemente no se grafica.
- No hay pantalla de configuración de canales: la lista es la que devuelve el backend.

### Roles con acceso
- **Owner / Admin / Manager / Receptionist** — pueden ver el bloque de canales en el dashboard según sus permisos generales de dashboard.
- **Barbers** — no ven este bloque.

### Sub-funcionalidades / acciones
- Copiar link con UTM (botón en `OnlineBookingScreen`).
- Visualización tipo donut chart y stacked bar en el dashboard.

---

## Técnico

### Componentes
- `src/components/Migrar/screens/Dashboard/Home.jsx` (líneas ~516-527, 599-607, 1291) — mapea `digitalChannels`, `campaignPerformance`, `conversionByChannel` a los widgets.
- `src/components/Migrar/screens/Settings/OnlineBookingScreen.jsx` (líneas 57-93, 400-433) — inputs UTM + generación del `bookingLinkWithUtm`.
- `src/components/Migrar/screens/Dashboard/widgets/DonutChart` / `RankingBar` / `StackedSegmentBar` — visualizaciones.

### Estado y contextos
- Estado local en `OnlineBookingScreen` (`utmSource`, `utmMedium`, `utmCampaign`).
- Dashboard usa `AppContext` para company/location al pedir data.

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| GET   | `dashboard/...` | Al filtrar el dashboard | La respuesta incluye `digitalChannels`, `campaignPerformance`, `conversionByChannel`. |
| GET   | `settings/online-booking` | On mount de Online Booking | Devuelve `company_booking_link` sin UTM. |

### Dependencias externas
- Ninguna integración directa. **No hay** Meta Graph API, Google Business Profile API, TikTok Marketing API ni WhatsApp Business API integradas en el frontend.

### Notas de implementación
- Los colores de los canales se generan con `channelColors` (paleta `var(--light-primary-blue-*)`).
- Cualquier "integración con WhatsApp/Instagram" que se prometa al usuario hoy es solo tracking, no envío de mensajes.
- Enlaces cruzados: [[Online Booking]], [[Reputation Overview]], [[Notifications Center]].
