# LiveTrafficStan

LiveTrafficStan V1.6.0 is a lightweight live map of aircraft and significant
vessels with truthful traffic identity, motion, altitude, country, and speed
presentation, plus an optional modeled orbital-object layer; optional search
and static context; private local playback; and an installable application
shell. It combines open data with one persistent MapLibre map in a responsive
React application without accounts, analytics, a server database, or
persistent location tracking.

**Public application:** <https://livetrafficstan.syntal.workers.dev>

![LiveTrafficStan V1.5 experience showing altitude-colored aircraft, distinct vessel silhouettes, and compact task panels](https://raw.githubusercontent.com/wiki/vasilyevstan/LiveTrafficStan/images/live-traffic-map-v150.png)

## What V1.6.0 provides

- ADSB.lol aircraft on one non-overlapping 20-second scheduler through the
  same-origin Worker, fixed Workers VPC Service, private Cloudflare Tunnel,
  and isolated OCI relay. Relay admission and provider failures remain
  truthful and affect aircraft only.
- Live Fintraffic Digitraffic vessels initialized by REST and updated through
  one MQTT connection.
- Distinct `Sailing vessel` and `Pleasure craft` silhouettes for reported
  Class A yachts at least 8 m long, moving at least one knot, and no more than
  120 seconds old. Many smaller Class B yachts remain outside Digitraffic
  coverage.
- Full-canvas traffic scope following settled pan, zoom, rotation, pitch,
  Center, and resize, with a truthful 100 km eligibility boundary.
- A default-off ORBITS layer that models a bounded 156-object CelesTrak
  payload/rocket-body/debris catalog locally with SGP4, including current
  subpoints, next-90-minute local-view crossings, and one selected predicted
  track. Its enabled-state count/pass summary stays visible while More is
  closed, and **VIEW** focuses the first modeled-object result without moving
  the camera. It is explicitly not live telemetry or an optical-visibility
  claim.
- Coordinate navigation, explicit-submit Photon named-place search, and
  privacy-safe one-shot browser location.
- Auto, Light, and Dark themes on one persistent MapLibre instance.
- Four aircraft silhouettes rendered in five theme-aware altitude colors,
  distinct vessel hulls, and small red dots only for valid reported speeds
  below one knot. Unknown speed is never presented as stopped.
- Fine-pointer hover summaries: callsign/type/registration for aircraft and
  name/flag/AIS destination for vessels. After a 500 ms dwell, aircraft may
  load one exact-ICAO24 provider photo and a reviewed exact-IMO vessel may load
  its bundled same-origin reference photo. Both paths remain isolated from
  traffic scheduling.
- Selected details with bundled request-free ICAO24 or MMSI country allocation
  and vessel speed in both km/h and knots.
- Five bundled historical vessel reference photos for Finlandia, Victoria I,
  Viking XPRS, Megastar, and MyStar. A photo appears only when a selected live
  vessel or stable fine-pointer hover reports the checksum-valid exact IMO in
  the reviewed manifest; author, fixed Commons revision, license, modification,
  and historical-image caveats remain visible.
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
  hover/HISTORY request, one direct ADSB.lol/VRS standing-data request when a
  new eligible live aircraft is selected, exact normalized callsign
  validation, local geographic plausibility, and a bounded six-hour current-tab
  success cache. Same-flight position updates stay passive. Provider
  `Retry-After` or a bounded local cooldown disables manual retry without
  scheduling one. The compact result is explicitly not a filed flight plan.
- Production-enabled rights-bounded Planespotters aircraft photos through the
  selected-details action or 500 ms fine-pointer dwell: exact ICAO24 lookup,
  direct unchanged provider image, visible photographer credit/source link,
  bounded current-tab JSON only, and no proxying or persistence. A matching
  hover result updates already-open selected details without another request.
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
| Aircraft | ADSB.lol | ODbL 1.0; same-origin Worker through private OCI relay |
| Marine | Fintraffic Digitraffic | CC BY 4.0; direct REST and MQTT |
| Place search | Photon / OpenStreetMap | Explicit submitted query; OSM attribution |
| Aircraft metadata | Mictronics aircraft database projection | Pinned ODC-By/DbCL static shards |
| Country allocation | Pinned MID and ICAO24 projections | Bundled Apache-2.0/CC0 lookup; no runtime request |
| Airports | OurAirports | Pinned public-domain large/medium projection |
| Ports | Natural Earth | Pinned public-domain generalized projection |
| METAR/SPECI | NOAA/NWS Aviation Weather Center | Same-origin proxy; generally U.S. public domain unless marked otherwise |
| Selected-aircraft plausible route | ADSB.lol / VRS Standing Data | One direct browser request on committed live selection; ADSB.lol ODbL 1.0 and standing data CC0 1.0 |
| Selected-aircraft photos | Planespotters | Direct browser request and unchanged provider-hosted image; enabled in production |
| Selected-vessel reference photos | Reviewed Wikimedia Commons files | Bundled versioned derivatives; exact valid IMO only; file-specific CC BY-SA 3.0, CC BY-SA 4.0, or CC0 1.0 |

LiveTrafficStan source is Apache-2.0. Distributed derivatives must preserve
applicable [`NOTICE`](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/NOTICE)
attribution. Runtime and bundled data keep their separate licenses, provenance,
and visible attribution.

## Where to go next

- [Product and V1.6.0 Scope](Product-and-V1-Scope)
- [Map Navigation, Location, and Themes](Map-Navigation-Location-and-Themes)
- [Orbital Tracking](Orbital-Tracking)
- [Aircraft Plausible Routes](Aircraft-Plausible-Routes)
- [Vessel Reference Photos](Vessel-Reference-Photos)
- [Architecture](Architecture)
- [Infrastructure and Hosting](Infrastructure-and-Hosting)
- [Configuration](Configuration)
- [Data Providers, Licensing, and Attribution](Data-Providers-Licensing-and-Attribution)
- [Local Development and Testing](Local-Development-and-Testing)
- [Troubleshooting and Provider Failure Modes](Troubleshooting-and-Provider-Failure-Modes)
- [Release Operations](Release-Operations)
- [Roadmap and GitHub Issue Index](Roadmap-and-GitHub-Issue-Index)

Current production, including orbital activation:

- deployed application source:
  [`94c1d35`](https://github.com/vasilyevstan/LiveTrafficStan/commit/94c1d35b3687cd26b4d0445005eaf38edfbf7964);
- orbital visibility deployment:
  [36554328684](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/36554328684);
- Cloudflare version:
  `50b2a0a0-b09d-4e7d-8851-61c0817c07cc`;
- client asset: `assets/index-BmhBmsdh.js`;
- deployed `index.html` SHA-256:
  `8355a66f740f01d99fc1df83057df4b6f29d913ced9c84d8907f412058e24f62`;
- build inputs: `application`, `oci-private-relay`, aircraft photos `true`,
  plausible routes `true`, orbital catalog `true`;
- orbital KV/Cron: namespace `59178d55418247c4bab473b52a5dc07d`,
  schedule `17 */2 * * *`;
- activation catalog: schema `1`, 156 records, digest
  `2cbe00a3285c7bdfd80fe07661b6a14b48279d0629e44c026c6306bb20453d5b`;
- first eligible Cron observation: triggers installed at
  `2026-09-28T21:46:41Z`; public checks through `22:31:54Z` remained on the
  exact validated bootstrap, so the first successful KV publication stays
  open in #162;
- orbital feature, infrastructure, hardening, and release PRs:
  [#164](https://github.com/vasilyevstan/LiveTrafficStan/pull/164),
  [#165](https://github.com/vasilyevstan/LiveTrafficStan/pull/165),
  [#171](https://github.com/vasilyevstan/LiveTrafficStan/pull/171), and
  [#173](https://github.com/vasilyevstan/LiveTrafficStan/pull/173);
- orbital visibility fix, ancestry sync, and release PRs:
  [#178](https://github.com/vasilyevstan/LiveTrafficStan/pull/178),
  [#179](https://github.com/vasilyevstan/LiveTrafficStan/pull/179), and
  [#180](https://github.com/vasilyevstan/LiveTrafficStan/pull/180);
- route feature, ancestry-sync, and release PRs:
  [#156](https://github.com/vasilyevstan/LiveTrafficStan/pull/156),
  [#157](https://github.com/vasilyevstan/LiveTrafficStan/pull/157), and
  [#158](https://github.com/vasilyevstan/LiveTrafficStan/pull/158);
- private transport bootstrap:
  [36267393879](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/36267393879);
- private-relay feature, ancestry-sync, and release PRs:
  [#149](https://github.com/vasilyevstan/LiveTrafficStan/pull/149),
  [#151](https://github.com/vasilyevstan/LiveTrafficStan/pull/151), and
  [#150](https://github.com/vasilyevstan/LiveTrafficStan/pull/150);
- pre-orbital compatibility rollback and smoke:
  [36488117751](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/36488117751);
- exact-current-main restoration and matching smoke:
  [36488245592](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/36488245592);
- fresh-profile orbital acceptance: zero startup request, one same-origin
  enable request, zero browser CelesTrak requests, one canvas, a visible
  `0 IN VIEW · 0 PASSES ≤90M` current production summary, fallback focus from
  **VIEW** to the ORBITS toggle, 156 visibly rendered world-view points,
  390x844 and 390x568 layout acceptance, and no orbital runtime exception;
- deterministic tests and the clean local production build separately proved
  the one-pass branch and focus transfer from **VIEW** to COSMOS 2550;
- deployment smoke for the current release ended red only because the
  independent private aircraft relay returned 502; the recurrence is tracked
  separately in
  [#174](https://github.com/vasilyevstan/LiveTrafficStan/issues/174), while
  the exact-release orbital endpoint and browser acceptance passed;
- rendered route acceptance: selecting live `BTI877` made exactly one route
  request and rendered TLL to BCN; a later aircraft refresh made no second
  route request; selecting live `FIN7DE` rendered HEL to TLL; one MapLibre
  canvas and zero horizontal overflow remained at 1280 and 390x844;
- aircraft transport acceptance remains the exact-release
  `200 application/json` response and private relay behavior recorded for relay
  source
  `1f9a2fd322f141fe761d3bf00113e1ab60526e6c`;
- selected-aircraft photo acceptance: selection made zero photo requests,
  stable hover made exactly one, and the same exact source appeared in the
  already-open details panel without another request.

The public `X-LiveTrafficStan-Release` header identifies the running
application source.

Reliable ADSB.lol delivery through the private relay in #11 and the Cloudflare
permission blocker #130 are delivered. Remaining explicit external work
includes airport-board authorization in #46. Issue #44 was superseded by the
truthfully labeled credential-free plausible-route scope; #114 and #140 are
delivered by the reviewed exact-IMO details/hover manifest; #155 delivered
automatic selected-aircraft route lookup and the compact result card. #162 is production-active but remains open for first successful scheduled KV
publication plus physical iOS/Android/FPS evidence; optional globe projection
is separate in #163.

Version-controlled repository documents remain the canonical technical source:
[`docs/`](https://github.com/vasilyevstan/LiveTrafficStan/tree/main/docs).
