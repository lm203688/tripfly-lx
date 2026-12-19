# TripFly — Microsoft Store Metadata (EN)

> All user-visible store copy is English. Product name: **TripFly**. Publisher: **LxStudio**.

## Identity

| Field | Value |
|---|---|
| Product name | TripFly — Local-first single-trip planning with AI itineraries |
| Publisher | LxStudio |
| Category | Travel |
| Age rating | G — no adult content, no data collection beyond local processing |
| Primary language | English (United States) |
| Price tier | Free with optional one-time Pro upgrade ($19.99 one-time) via Paddle (out-of-band) |

## PWABuilder inputs

| Field | Value |
|---|---|
| App URL | https://lm203688.github.io/tripfly-lx/ |
| Web manifest URL | https://lm203688.github.io/tripfly-lx/manifest.webmanifest |
| Package name | com.lxstudio.tripfly |
| Publisher display name | LxStudio |
| Support URL | https://lm203688.github.io/tripfly-lx/ |

## Short description (limit 100 chars)

> Local-first single-trip planning with AI itineraries

## Long description

Plan one trip from start to finish, in one local place: set the dates, destination and budget, add each day's places with addresses, times and costs, tick off a packing and to-do checklist, and keep the budget total and what is left in view. Bring your own Gemini key: AI builds a draft daily plan, route, budget split and checklist from your trip details. All data stays on your device and works offline. No servers, no accounts, no telemetry.

**Everything is stored on your device.** No servers, no accounts, no telemetry. AI features use your own key (Google Gemini (bring your own key)); requests go directly from your app to that provider — we are not in the middle.

**Free** — no account, no sign-up: Plan one trip by hand, add places and a checklist, see budget totals, plus up to ~20 AI generations per month

**Pro (one-time, via Paddle)**: Everything in Free, unlimited AI itinerary, route, budget and checklist generation, plus export ($19.99 one-time).

**FAQ**

- **Where is my trip data stored?** On your device in IndexedDB. Nothing is uploaded, and the app works offline.
- **How does the AI itinerary work?** It uses a bring-your-own-key model. Your trip details are sent straight from your browser to the provider you configure (Gemini); we are not in the middle and we do not store the request.
- **Does TripFly book flights or hotels?** No. TripFly is a trip planning tool. It does not book travel, sell tickets, or provide financial advice. The open-in-maps link just opens your own maps app to the address.
- **Is there a free version?** Yes - plan one trip by hand with places, checklist and budget totals, plus up to ~20 AI generations per month. Pro removes the AI limit.
- **How much is Pro?** $19.99 one-time, no subscription.

## Keywords

trip planner, itinerary, travel plan, vacation, packing list, travel budget, single trip, local

## Screenshots (1920×1080, English captions — captured with the store screenshot pipeline)

| File | Caption |
|---|---|
| `screenshots/TripFly_1_home.png` | Trip header with destination, dates, budget and what is left |
| `screenshots/TripFly_2_days.png` | Daily plan: places with addresses, times and costs |
| `screenshots/TripFly_3_checklist.png` | Checklist and budget: packing items and per-day totals |
| `screenshots/TripFly_4_pro.png` | Pro: one-time unlock of unlimited AI itineraries |
| `screenshots/TripFly_5_settings.png` | Settings: bring-your-own-key provider, API key held for the session only |

## Icons

- 44×44 (store), 50×50, 120×120, 192×192, 512×512 (repo icons/ directory, all generated at assembly).
- Design: product icon glyph, no text.

## Legal / privacy URLs (live)

- Privacy policy: https://lm203688.github.io/tripfly-lx/pages/privacy.html
- Terms of service: https://lm203688.github.io/tripfly-lx/pages/terms.html
- Refund policy: https://lm203688.github.io/tripfly-lx/pages/refund.html

## Release notes

v1.0.0 initial release.

## Open item — out-of-band Paddle (O3)

The Pro upgrade is purchased through **Paddle** (out-of-band checkout), not Microsoft IAP. This path is validated live on PicPress Pro and TextLoom (both MSIX + out-of-band Paddle). If certification flags in-app payments, submit the free-tier store build and keep the PWA (with Paddle Pro) as the full version.
