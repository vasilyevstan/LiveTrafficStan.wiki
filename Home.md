# LiveTrafficStan

LiveTrafficStan V1.5.0 is a lightweight live map of aircraft and significant
vessels with truthful traffic identity, motion, altitude, country, and speed
presentation; optional search and static context; private local playback; and
an installable application shell. It combines open data with one persistent
MapLibre map in a responsive React application without accounts, analytics, a
server database, or persistent location tracking.

![LiveTrafficStan V1.5.0 showing altitude-colored aircraft, distinct vessel silhouettes, and compact task panels](https://raw.githubusercontent.com/wiki/vasilyevstan/LiveTrafficStan/images/live-traffic-map-v150.png)

## What V1.5.0 provides

- Live ADSB.lol aircraft on one non-overlapping 20-second scheduler.
- Live Fintraffic Digitraffic vessels initialized by REST and updated through
  one MQTT connection.
- Full-canvas traffic scope following settled pan, zoom, rotation, pitch,
  Center, and resize, with a truthful 100 km eligibility boundary.
- Coordinate navigation, explicit-submit Photon named-place search, and
  privacy-safe one-shot browser location.
- Auto, Light, and Dark themes on one persistent MapLibre instance.
- Four aircraft silhouettes rendered in five theme-aware altitude colors,
  distinct vessel hulls, and small red dots only for valid reported speeds
  below one knot. Unknown speed is never presented as stopped.
- Fine-pointer hover summaries using already-loaded data only: callsign/type/
  registration for aircraft and name/flag/AIS destination for vessels.
- Selected details with bundled request-free ICAO24 or MMSI country allocation
  and vessel speed in both km/h and knots.
- Local current-aircraft and vessel search plus typed vessel filters.
- Licensed selected-aircraft metadata, optional OurAirports context, optional
  Natural Earth port context, separate AIR/SEA clustering, and bounded
  NOAA/NWS Aviation Weather Center METAR/SPECI observations.
- Exact-first marker selection plus a touch-only unique-marker fallback.
- Selected traffic retains its marker, neutral halo, details, trail, and exact
  camera through incremental source updates and theme changes.
- Two compact task panels: **Operations** for Center, traffic layers, recovery,
  discovery, context, provenance, and the traffic legend; **Location &
  Settings** for the one mounted location input, theme, trails, browser
  location, history, preferences, sharing, reset, and app state.
- Mutually exclusive native **More** disclosures, active HISTORY controls and
  urgent recovery outside collapsed content, deterministic focus return, and a
  touchable map strip at both 390x844 and 390x568.
- Configurable selected trails and default-off private origin-local IndexedDB
  history with bounded retention, playback, scrub, speed, and Return to Live.
- Versioned preferences and explicit rounded share links that never
  automatically save Home, search text, selection, or history.
- An installable shell that caches only versioned application files, supports
  explicit updates and two-generation handover, and truthfully distinguishes
  retained HISTORY from unavailable live traffic and uncached basemap tiles.
- A guarded selected-flight route foundation: no selection-time request,
  explicit **Find route**, exact callsign/ICAO24 matching, a global attempt
  guard, and a bounded six-hour current-tab success cache. Production remains
  disabled pending [Issue #44](https://github.com/vasilyevstan/LiveTrafficStan/issues/44).
- A rights-bounded aircraft-photo foundation: no selection-time request,
  explicit exact-ICAO24 lookup, direct unchanged provider image, visible
  photographer credit, and bounded current-tab JSON only. Production remains
  disabled pending [Issue #79](https://github.com/vasilyevstan/LiveTrafficStan/issues/79).
- A deploy-ready Cloudflare Worker/static-assets boundary. Public deployment
  remains blocked by permanent Cloudflare authorization in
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
| Country allocation | Pinned MID and ICAO24 projections | Bundled Apache-2.0/CC0 lookup; no runtime request |
| Airports | OurAirports | Pinned public-domain large/medium projection |
| Ports | Natural Earth | Pinned public-domain generalized projection |
| METAR/SPECI | NOAA/NWS Aviation Weather Center | Same-origin proxy; generally U.S. public domain unless marked otherwise |
| Selected-flight route evaluation | aviationstack | Explicit same-origin Worker request; disabled in production |
| Selected-aircraft photo evaluation | Planespotters | Explicit direct browser request; disabled in production |

LiveTrafficStan source is Apache-2.0. Distributed derivatives must preserve
applicable [`NOTICE`](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/NOTICE)
attribution. Runtime and bundled data keep their separate licenses, provenance,
and visible attribution.

## Where to go next

- [Product and V1.5.0 Scope](Product-and-V1-Scope)
- [Map Navigation, Location, and Themes](Map-Navigation-Location-and-Themes)
- [Architecture](Architecture)
- [Configuration](Configuration)
- [Data Providers, Licensing, and Attribution](Data-Providers-Licensing-and-Attribution)
- [Local Development and Testing](Local-Development-and-Testing)
- [Troubleshooting and Provider Failure Modes](Troubleshooting-and-Provider-Failure-Modes)
- [Roadmap and GitHub Issue Index](Roadmap-and-GitHub-Issue-Index)

V1.5.0 was released through
[PR #89](https://github.com/vasilyevstan/LiveTrafficStan/pull/89) at
[`1b67bdb`](https://github.com/vasilyevstan/LiveTrafficStan/commit/1b67bdb9faaff82ec313a356cc779b4b9e474d2d).
The accepted source was
[`d6c9a9b`](https://github.com/vasilyevstan/LiveTrafficStan/commit/d6c9a9b18e0a7eb031c88116c6726a54acdbb489);
both commits have tree `7f8a785dc87fea7b1c49260124558b2ba84983d4`.
Exact released-`main` validation
[35762138798](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/35762138798)
passed. Persistent `dev` was fast-forwarded to the same release commit and
passed [35762305300](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/35762305300).

No Cloudflare production workflow was dispatched. Public deployment remains
blocked by #39, selected-flight route production enablement by #44, airport
boards by #46, and aircraft/vessel photo authorization by #79.

Version-controlled repository documents remain the canonical technical source:
[`docs/`](https://github.com/vasilyevstan/LiveTrafficStan/tree/main/docs).
