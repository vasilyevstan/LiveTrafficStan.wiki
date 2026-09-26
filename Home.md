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
  selection-time request, a prominent action directly below the aircraft
  heading, one direct ADSB.lol/VRS standing-data request after
  **Find plausible route**, exact normalized callsign validation, local
  geographic plausibility, and a bounded six-hour current-tab success cache.
  Provider `Retry-After` or a bounded local cooldown disables immediate retry
  without scheduling one. The result is explicitly not a filed flight plan,
  schedule, date-specific departure/arrival, diversion, or operational status.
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
| Selected-aircraft plausible route | ADSB.lol / VRS Standing Data | Direct explicit browser request; ADSB.lol ODbL 1.0 and standing data CC0 1.0 |
| Selected-aircraft photos | Planespotters | Direct browser request and unchanged provider-hosted image; enabled in production |
| Selected-vessel reference photos | Reviewed Wikimedia Commons files | Bundled versioned derivatives; exact valid IMO only; file-specific CC BY-SA 3.0, CC BY-SA 4.0, or CC0 1.0 |

LiveTrafficStan source is Apache-2.0. Distributed derivatives must preserve
applicable [`NOTICE`](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/NOTICE)
attribution. Runtime and bundled data keep their separate licenses, provenance,
and visible attribution.

## Where to go next

- [Product and V1.6.0 Scope](Product-and-V1-Scope)
- [Map Navigation, Location, and Themes](Map-Navigation-Location-and-Themes)
- [Aircraft Plausible Routes](Aircraft-Plausible-Routes)
- [Vessel Reference Photos](Vessel-Reference-Photos)
- [Architecture](Architecture)
- [Configuration](Configuration)
- [Data Providers, Licensing, and Attribution](Data-Providers-Licensing-and-Attribution)
- [Local Development and Testing](Local-Development-and-Testing)
- [Troubleshooting and Provider Failure Modes](Troubleshooting-and-Provider-Failure-Modes)
- [Release Operations](Release-Operations)
- [Roadmap and GitHub Issue Index](Roadmap-and-GitHub-Issue-Index)

Current V1.6.0 production:

- deployed application source:
  [`1f9a2fd`](https://github.com/vasilyevstan/LiveTrafficStan/commit/1f9a2fd322f141fe761d3bf00113e1ab60526e6c);
- application-source validation:
  [36268497210](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/36268497210);
- production deployment and smoke:
  [36268576908](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/36268576908);
- Cloudflare version:
  `2a8af0fb-fab5-42ce-a37b-5ea2053c3c37`;
- deployed `index.html` SHA-256:
  `18d70a60fc56c9aae86bb704ea9745cc3094658b06890702c5e5b86a96214117`;
- build inputs: `application`, `oci-private-relay`, aircraft photos `true`,
  plausible routes `true`;
- private transport bootstrap:
  [36267393879](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/36267393879);
- private-relay feature, ancestry-sync, and release PRs:
  [#149](https://github.com/vasilyevstan/LiveTrafficStan/pull/149),
  [#151](https://github.com/vasilyevstan/LiveTrafficStan/pull/151), and
  [#150](https://github.com/vasilyevstan/LiveTrafficStan/pull/150);
- rollback to accepted V1.5.3 and smoke:
  [36188474191](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/36188474191);
- restoration and matching smoke:
  [36188545228](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/36188545228);
- rendered acceptance: exact-release `200 application/json`, a bounded local
  `503 Retry-After: 19` followed by `200`, four real aircraft rendered,
  one MapLibre canvas, and no horizontal overflow at 1280x900 or 390x844;
- selected-aircraft photo acceptance: selection made zero photo requests,
  stable hover made exactly one, and the same exact source appeared in the
  already-open details panel without another request.

The public `X-LiveTrafficStan-Release` header identifies the running
application source.

Reliable ADSB.lol delivery through the private relay in #11 and the Cloudflare
permission blocker #130 are delivered. Remaining explicit external work
includes airport-board authorization in #46. Issue #44 was superseded by the
truthfully labeled credential-free plausible-route scope; #114 and #140 are
delivered by the reviewed exact-IMO details/hover manifest.

Version-controlled repository documents remain the canonical technical source:
[`docs/`](https://github.com/vasilyevstan/LiveTrafficStan/tree/main/docs).
