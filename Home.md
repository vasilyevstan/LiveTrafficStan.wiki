# LiveTrafficStan

LiveTrafficStan V1.6.0 is a lightweight live map of aircraft and significant
vessels with truthful traffic identity, motion, altitude, country, and speed
presentation; optional search and static context; private local playback; and
an installable application shell. It combines open data with one persistent
MapLibre map in a responsive React application without accounts, analytics, a
server database, or persistent location tracking.

**Public application:** <https://livetrafficstan.syntal.workers.dev>

![LiveTrafficStan V1.5 experience showing altitude-colored aircraft, distinct vessel silhouettes, and compact task panels](https://raw.githubusercontent.com/wiki/vasilyevstan/LiveTrafficStan/images/live-traffic-map-v150.png)

## What V1.6.0 provides

- ADSB.lol aircraft on one non-overlapping 20-second scheduler, with truthful
  unavailable state when shared Cloudflare egress is throttled.
- Live Fintraffic Digitraffic vessels initialized by REST and updated through
  one MQTT connection.
- Distinct `Sailing vessel` and `Pleasure craft` silhouettes for reported
  Class A yachts at least 8 m long, moving at least one knot, and no more than
  120 seconds old. Many smaller Class B yachts remain outside Digitraffic
  coverage.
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
- A production-enabled selected-aircraft **Plausible route**: no
  selection-time request, one direct ADSB.lol/VRS standing-data request after
  **Find plausible route**, exact normalized callsign validation, local
  geographic plausibility, and a bounded six-hour current-tab success cache.
  It is explicitly not a filed flight plan, schedule, diversion, or
  operational status.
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
| Selected-aircraft plausible route | ADSB.lol / VRS Standing Data | Direct explicit browser request; ADSB.lol ODbL 1.0 and standing data CC0 1.0 |
| Selected-aircraft photos | Planespotters | Direct browser request and unchanged provider-hosted image; enabled in production |

LiveTrafficStan source is Apache-2.0. Distributed derivatives must preserve
applicable [`NOTICE`](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/NOTICE)
attribution. Runtime and bundled data keep their separate licenses, provenance,
and visible attribution.

## Where to go next

- [Product and V1.6.0 Scope](Product-and-V1-Scope)
- [Map Navigation, Location, and Themes](Map-Navigation-Location-and-Themes)
- [Architecture](Architecture)
- [Configuration](Configuration)
- [Data Providers, Licensing, and Attribution](Data-Providers-Licensing-and-Attribution)
- [Local Development and Testing](Local-Development-and-Testing)
- [Troubleshooting and Provider Failure Modes](Troubleshooting-and-Provider-Failure-Modes)
- [Roadmap and GitHub Issue Index](Roadmap-and-GitHub-Issue-Index)

Current V1.6.0 production:

- deployed application source:
  [`05bb39a`](https://github.com/vasilyevstan/LiveTrafficStan/commit/05bb39a0620f8ef2304c8bc96d1988ecded5325d);
- application-source validation:
  [36188141347](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/36188141347);
- production deployment and smoke:
  [36188232329](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/36188232329);
- Cloudflare version:
  `8fc9005c-b47a-4bcb-98bd-2c3b6e9cc9ad`;
- rollback to accepted V1.5.3 and smoke:
  [36188474191](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/36188474191);
- restoration and matching smoke:
  [36188545228](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/36188545228).
- documentation-only repository `main`:
  [`df7c1e9`](https://github.com/vasilyevstan/LiveTrafficStan/commit/df7c1e96f7f9a058098d463f8642acc6bb52aa25),
  validated by
  [36188840228](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/36188840228);
- ancestry-synchronized persistent `dev`:
  [`f769e5d`](https://github.com/vasilyevstan/LiveTrafficStan/commit/f769e5deca3eb2a7b47dc1b35eec6c2b75e91cec),
  validated by
  [36188896285](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/36188896285).

The documentation-only commits do not change the deployed artifact. The public
`X-LiveTrafficStan-Release` header continues to identify the running
application source.

Remaining explicit work is limited to reliable ADSB.lol access from shared
Cloudflare egress in #11, airport-board authorization in #46, and
exact-identity, rights-cleared vessel-photo authorization in #114. Issue #44
was superseded by the truthfully labeled credential-free plausible-route
scope.

Version-controlled repository documents remain the canonical technical source:
[`docs/`](https://github.com/vasilyevstan/LiveTrafficStan/tree/main/docs).
