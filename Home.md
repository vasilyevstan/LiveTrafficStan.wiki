# LiveTrafficStan

LiveTrafficStan V1.3 is a lightweight live map of aircraft and significant
vessels with optional search, static context, clustering, and observed aviation
weather. It combines open data with one persistent MapLibre map in a responsive
React application without accounts, analytics, a user database, or persistent
location tracking.

![LiveTrafficStan V1.3 showing Tallinn-area context, clusters, and METAR controls](https://raw.githubusercontent.com/vasilyevstan/LiveTrafficStan/main/docs/images/live-traffic-map.png)

## What V1.3 provides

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
- A scrollable mobile control panel that preserves a touchable map strip at
  both 390x844 and 390x568.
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

- [Product and V1.3 Scope](Product-and-V1-Scope)
- [Map Navigation, Location, and Themes](Map-Navigation-Location-and-Themes)
- [Architecture](Architecture)
- [Configuration](Configuration)
- [Data Providers, Licensing, and Attribution](Data-Providers-Licensing-and-Attribution)
- [Local Development and Testing](Local-Development-and-Testing)
- [Troubleshooting and Provider Failure Modes](Troubleshooting-and-Provider-Failure-Modes)
- [Roadmap and GitHub Issue Index](Roadmap-and-GitHub-Issue-Index)

V1.3 runtime behavior was released through
[PR #51](https://github.com/vasilyevstan/LiveTrafficStan/pull/51) at
[`bee6747`](https://github.com/vasilyevstan/LiveTrafficStan/commit/bee67479f54d892adb59e35e10b48d6d5d87cbe3).
The current validated `main` head is
[`9fb6b67`](https://github.com/vasilyevstan/LiveTrafficStan/commit/9fb6b677afb81451269f7e9809f2f01f3550304a)
after the documentation-only V1.3 screenshot release in
[PR #53](https://github.com/vasilyevstan/LiveTrafficStan/pull/53).

Version-controlled repository documents remain the canonical technical source:
[`docs/`](https://github.com/vasilyevstan/LiveTrafficStan/tree/main/docs).
