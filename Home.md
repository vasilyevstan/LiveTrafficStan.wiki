# LiveTrafficStan

LiveTrafficStan V1.5.3 is a lightweight live map of aircraft and significant
vessels with truthful traffic identity, motion, altitude, country, and speed
presentation; optional search and static context; private local playback; and
an installable application shell. It combines open data with one persistent
MapLibre map in a responsive React application without accounts, analytics, a
server database, or persistent location tracking.

**Public application:** <https://livetrafficstan.syntal.workers.dev>

![LiveTrafficStan V1.5 experience showing altitude-colored aircraft, distinct vessel silhouettes, and compact task panels](https://raw.githubusercontent.com/wiki/vasilyevstan/LiveTrafficStan/images/live-traffic-map-v150.png)

## What V1.5.3 provides

- ADSB.lol aircraft on one non-overlapping 20-second scheduler, with truthful
  unavailable state when shared Cloudflare egress is throttled.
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
- Fine-pointer hover summaries: callsign/type/registration for aircraft and
  name/flag/AIS destination for vessels. Aircraft photo lookup begins only
  after a 500 ms dwell and remains isolated from traffic scheduling.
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
- Production-enabled rights-bounded Planespotters aircraft photos through the
  selected-details action or 500 ms fine-pointer dwell: exact ICAO24 lookup,
  direct unchanged provider image, visible photographer credit/source link,
  bounded current-tab JSON only, and no proxying or persistence.
- A live Cloudflare Workers Free deployment containing the client, Static
  Assets, strict aircraft/weather routes, exact-SHA smoke, and protected
  prior-version rollback/restoration.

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
| Selected-aircraft photos | Planespotters | Direct browser request and unchanged provider-hosted image; enabled in production |

LiveTrafficStan source is Apache-2.0. Distributed derivatives must preserve
applicable [`NOTICE`](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/NOTICE)
attribution. Runtime and bundled data keep their separate licenses, provenance,
and visible attribution.

## Where to go next

- [Product and V1.5.3 Scope](Product-and-V1-Scope)
- [Map Navigation, Location, and Themes](Map-Navigation-Location-and-Themes)
- [Architecture](Architecture)
- [Configuration](Configuration)
- [Data Providers, Licensing, and Attribution](Data-Providers-Licensing-and-Attribution)
- [Local Development and Testing](Local-Development-and-Testing)
- [Troubleshooting and Provider Failure Modes](Troubleshooting-and-Provider-Failure-Modes)
- [Roadmap and GitHub Issue Index](Roadmap-and-GitHub-Issue-Index)

Current V1.5.3 production:

- deployed application source:
  [`6d13290`](https://github.com/vasilyevstan/LiveTrafficStan/commit/6d132907525f4f1479ae2b4f94485d76c151b86a);
- deployed application tree: `78533479c6e1306803264979f95b1d27d93f9ba4`;
- application-source validation:
  [35922291298](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/35922291298);
- production deployment and smoke:
  [35922373328](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/35922373328);
- Cloudflare version:
  `5b17eeb9-e6ad-4720-8a8e-c52725b18aba`;
- rollback to prior accepted V1.5.3 and smoke:
  [35922516989](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/35922516989);
- restoration and matching smoke:
  [35922782775](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/35922782775).
- documentation-only repository `main`:
  [`9f2e739`](https://github.com/vasilyevstan/LiveTrafficStan/commit/9f2e73923dbd210f3ed1bcff260a7178b8efcf69),
  validated by
  [35927124849](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/35927124849);
- ancestry-synchronized persistent `dev`:
  [`e6b493b`](https://github.com/vasilyevstan/LiveTrafficStan/commit/e6b493bda7028e8a8f49a098ccfa6567b544acdc),
  validated by
  [35927264565](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/35927264565).

The documentation-only commits do not change the deployed artifact. The public
`X-LiveTrafficStan-Release` header continues to identify the running
application source.

Remaining explicit work is limited to reliable ADSB.lol access from shared
Cloudflare egress in #11, selected-flight route authorization in #44,
airport-board authorization in #46, and exact-identity vessel-photo
authorization in #114.

Version-controlled repository documents remain the canonical technical source:
[`docs/`](https://github.com/vasilyevstan/LiveTrafficStan/tree/main/docs).
