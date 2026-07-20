---
title: Channels
tags: [barberlytics, frontend, marketing, feature]
updated: 2026-07-20
type: feature
---
# Channels

## Route

`internal` — not a navigable screen; channels are shown as a visualization in the dashboard and as UTM parameters in `Online Booking`.

## Functional

### Description
"Digital channels" is the booking-origin classification that Barberlytics reports in the dashboard. Currently the supported channels are `Google`, `Facebook`, `Instagram`, `TikTok`, `WhatsApp`, and `direct` (direct traffic). Attribution is done via **UTM parameters** that the owner pastes into the public booking link; there is no OAuth or API integration with any social platform.

### Flows
1. The owner goes to `/online-booking` and copies the public link (`company_booking_link`).
2. In the "UTM tracking" section they enter `utm_source`, `utm_medium`, `utm_campaign`.
3. The UI concatenates the parameters onto the link: `?utm_source=facebook&utm_medium=cpc&utm_campaign=black_friday`.
4. That link is published in the external campaign (Meta Ads, Google Ads, story, etc.).
5. When a customer books from that link, the backend stores the `channel` in the booking.
6. The dashboard (`Home.jsx`) shows:
   - `dataDash.digitalChannels.channels` — total bookings per channel.
   - `dataDash.conversionByChannel.channels` — conversion rate per channel.
   - `dataDash.campaignPerformance.campaigns` — performance per campaign.

**Alternative flows / edge cases**
- `channel === 'direct'` when the booking carries no UTM. In the dashboard it is translated as `t("dashboard.direct")`.
- If a channel does not appear in the backend response, it is simply not charted.
- There is no channel configuration screen: the list is whatever the backend returns.

### Roles with access
- **Owner / Admin / Manager / Receptionist** — can see the channels block in the dashboard according to their general dashboard permissions.
- **Barbers** — do not see this block.

### Sub-features / actions
- Copy link with UTM (button in `OnlineBookingScreen`).
- Donut chart and stacked bar visualizations in the dashboard.

---

## Technical

### Components
- `src/components/Migrar/screens/Dashboard/Home.jsx` (lines ~516-527, 599-607, 1291) — maps `digitalChannels`, `campaignPerformance`, `conversionByChannel` to the widgets.
- `src/components/Migrar/screens/Settings/OnlineBookingScreen.jsx` (lines 57-93, 400-433) — UTM inputs + generation of the `bookingLinkWithUtm`.
- `src/components/Migrar/screens/Dashboard/widgets/DonutChart` / `RankingBar` / `StackedSegmentBar` — visualizations.

### State & contexts
- Local state in `OnlineBookingScreen` (`utmSource`, `utmMedium`, `utmCampaign`).
- The dashboard uses `AppContext` for company/location when requesting data.

### Endpoints consumed
| Verb | Path | When | Notes |
|-------|------|--------|-------|
| GET   | `dashboard/...` | When filtering the dashboard | The response includes `digitalChannels`, `campaignPerformance`, `conversionByChannel`. |
| GET   | `settings/online-booking` | On mount of Online Booking | Returns `company_booking_link` without UTM. |

### External dependencies
- No direct integration. There is **no** Meta Graph API, Google Business Profile API, TikTok Marketing API, or WhatsApp Business API integrated in the frontend.

### Implementation notes
- The channel colors are generated with `channelColors` (palette `var(--light-primary-blue-*)`).
- Any "integration with WhatsApp/Instagram" promised to the user today is only tracking, not message sending.
- Cross-links: [[Online Booking]], [[Reputation Overview]], [[Notifications Center]].
