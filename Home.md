# LiveTrafficStan

LiveTrafficStan V1.4.1 is a lightweight live map of aircraft and significant
vessels with optional search, static context, clustering, observed aviation
weather, private local playback, portable preferences, and an installable
application shell. It combines open data with one persistent MapLibre map in a
responsive React application without accounts, analytics, a server database, or
persistent location tracking.

![LiveTrafficStan V1.4.1 showing Tallinn-area traffic and compact task panels](https://raw.githubusercontent.com/wiki/vasilyevstan/LiveTrafficStan/images/live-traffic-map-v141.png)

## What V1.4.1 provides

- Live ADSB.lol aircraft on one non-overlapping 20-second scheduler.
- Live Fintraffic Digitraffic vessels initialized by REST and updated through
  one MQTT connection.
- Full-canvas traffic scope following settled pan, zoom, rotation, pitch,
  Center, and resize, with a truthful 100 km eligibility boundary.
- Coordinate navigation and explicit-submit Photon named-place search.
- Privacy-safe one-shot browser location with rounded session-only coordinates.
- Auto, Light, and Dark themes on one persistent MapLibre instance.
- Local current-aircraft and vessel search plus typed vessel filters.
- Licensed selected-aircraft metadata, optional OurAirports context, and
  optional Natural Earth port context.
- Default-off separate AIR/SEA clustering with deterministic expansion.
- Default-off NOAA/NWS Aviation Weather Center METAR/SPECI observations with
  timestamps, age, details, attribution, and isolated failure.
- Exact-first marker selection plus a touch-only unique-marker fallback.
- Selected aircraft and vessel markers retain their complete rendered
  properties, selected halo, details, and exact camera through incremental
  source updates.
- Two compact task panels: **Navigate and Explore** for search/navigation/live
  layers and **Settings** for theme/trails/preferences. Secondary controls use
  mutually exclusive native **More** disclosures.
- Active HISTORY playback and one urgent recovery action remain reachable
  while both disclosures are closed.
- A bounded expanded panel stack that preserves a real touchable map strip at
  both 390x844 and 390x568.
- Configurable 5/15/30/60-minute selected trails.
- Default-off private origin-local IndexedDB history with bounded 1/6/24-hour
  retention, explicit HISTORY playback, scrub, speed, and Return to Live.
- A validated preference schema for themes, units, layers, structured vessel
  filters, and trail settings.
- Explicit share links for rounded camera and allowlisted control state; links
  never automatically save browser Home, searches, selection, or history.
- Metric or aviation/nautical presentation without changing provider queries
  or metric domain values.
- An installable shell that caches only versioned application files. Cold
  offline startup states that live traffic and basemap tiles are unavailable
  while retained private history can render over a plain local background.
- Explicit application updates, two-generation cache handover, and a protected
  retirement build that preserves preferences and private history.
- A deploy-ready Cloudflare Worker/static-assets boundary. Public deployment
  remains blocked only on authorized Cloudflare account credentials in
  [Issue #39](https://github.com/vasilyevstan/LiveTrafficStan/issues/39).

## Start locally

```bash
git clone https://github.com/vasilyevstan/LiveTrafficStan.git
cd LiveTrafficStan
npm install
npm run dev
```

Open <http://localhost:5173>. Checked-in defaults require no provider API key.
Vite supplies the local fixed aircraft and weather proxy routes.

## Provider and context summary

| Purpose | Source | Access / rights |
| --- | --- | --- |
| Map | OpenFreeMap, OpenMapTiles, OpenStreetMap | Direct browser access; visible attribution |
| Aircraft | ADSB.lol | ODbL 1.0; same-origin proxy |
| Marine | Fintraffic Digitraffic | CC BY 4.0; direct REST and MQTT |
| Place search | Photon / OpenStreetMap | Explicit submitted query; OSM attribution |
| Aircraft metadata | Mictronics aircraft database projection | Pinned ODC-By/DbCL static shards |
| Airports | OurAirports | Pinned public-domain large/medium projection |
| Ports | Natural Earth | Pinned public-domain generalized projection |
| METAR/SPECI | NOAA/NWS Aviation Weather Center | Same-origin proxy; generally U.S. public domain unless marked otherwise |

LiveTrafficStan source is Apache-2.0. Distributed derivatives must preserve
applicable [`NOTICE`](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/NOTICE)
attribution. Runtime and bundled data keep their separate licenses, provenance,
and visible attribution.

## Where to go next

- [Product and V1.4.1 Scope](Product-and-V1-Scope)
- [Map Navigation, Location, and Themes](Map-Navigation-Location-and-Themes)
- [Architecture](Architecture)
- [Configuration](Configuration)
- [Data Providers, Licensing, and Attribution](Data-Providers-Licensing-and-Attribution)
- [Local Development and Testing](Local-Development-and-Testing)
- [Troubleshooting and Provider Failure Modes](Troubleshooting-and-Provider-Failure-Modes)
- [Roadmap and GitHub Issue Index](Roadmap-and-GitHub-Issue-Index)

V1.4.1 was released through
[PR #71](https://github.com/vasilyevstan/LiveTrafficStan/pull/71) at
[`389a045`](https://github.com/vasilyevstan/LiveTrafficStan/commit/389a0457d1831cbc787e04f8ae85721eb25e5296).
The accepted source was
[`e7cc9cc`](https://github.com/vasilyevstan/LiveTrafficStan/commit/e7cc9ccd27d3e288ae38057740bb670e0b10ac17);
both commits have tree `ac97d4eb608c1ba31410651e8983f361e8ae754a`.
Exact released-`main` validation run
[35467051431](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/35467051431)
passed. Persistent `dev` was fast-forwarded to the same release commit and
passed [run 35467097938](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/35467097938).
No Cloudflare production workflow was dispatched while
[Issue #39](https://github.com/vasilyevstan/LiveTrafficStan/issues/39) remains
open.

Version-controlled repository documents remain the canonical technical source:
[`docs/`](https://github.com/vasilyevstan/LiveTrafficStan/tree/main/docs).
