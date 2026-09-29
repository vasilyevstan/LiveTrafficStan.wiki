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
- Nine distinct map-scale vessel silhouettes for the existing truthful AIS
  presentation classes: generic, cargo, tanker, passenger, fishing, exact
  type-52 tug/service, sailing, pleasure, and high-speed. Sailing and pleasure
  overrides still require the existing length, motion, freshness, and filter
  eligibility; many smaller Class B yachts remain outside Digitraffic
  coverage.
- Full-canvas traffic scope following settled pan, zoom, rotation, pitch,
  Center, and resize, with a truthful 100 km eligibility boundary.
- A default-off ORBITS layer that models a bounded 156-object CelesTrak
  payload/rocket-body/debris catalog locally with SGP4, including current
  subpoints, next-90-minute local-view crossings, and one selected predicted
  track. Its toggle is directly beside Aircraft and Ships; the enabled-state
  count/pass summary stays visible while More is closed, and **VIEW** focuses
  the first modeled-object result without moving the camera. The wider status
  panel mirrors that state separately from live-traffic health. It is
  explicitly not live telemetry or an optical-visibility claim. Exact current
  Hubble and ISS identities additionally receive reviewed NASA-sourced purpose
  text and one bounded, validated same-origin photograph; every other object
  retains an explicit no-purpose/no-image fallback.
- Orbital `PAY`, `R/B`, `DEB`, and `UNK` classes use satellite, spent-stage,
  fragment, and unknown-object symbols instead of color-only dots. Exact
  SATCAT type remains the sole classifier; the artwork does not claim the
  exact physical shape of an object.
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
- Two compact task panels: **Operations** keeps Center, Aircraft, Ships, and
  Orbits visible and separates secondary work into session-only Layers, Find,
  Context, Orbits, and Sources views; **Location & Settings** owns the one
  mounted location input, theme, trails, browser location, history,
  preferences, sharing, reset, and app state.
- Mutually exclusive native **More** disclosures, active HISTORY controls and
  urgent recovery outside collapsed content, deterministic focus return, and a
  touchable map strip at both 390x844 and 390x568.
- One vertical scroll owner per open More disclosure. The shared stack follows
  the current visual viewport rather than only the layout viewport, and the
  task selector scrolls away instead of covering the final result. Orbital
  results expand inside Operations rather than creating hidden nested
  scrolling. The duplicate traffic legend remains intentionally omitted.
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
| Modeled orbital objects | CelesTrak GP/OMM and SATCAT | Protected scheduled snapshot; visible CelesTrak attribution; positions modeled locally with SGP4 |
| Selected Hubble/ISS context | NASA mission pages and Image and Video Library | Two-record exact-NORAD manifest; bundled immutable photographs; visible source, credit, rights, and no-endorsement caveat |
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

Current production, including distinct map symbols and fail-closed smoke
hardening:

- deployed application source:
  [`18082a1e`](https://github.com/vasilyevstan/LiveTrafficStan/commit/18082a1e78d5bb9b0c2565f1fe82ae675e1cc9a8);
- exact merged-`main` validation:
  [36641143297](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/36641143297);
- canonical deployment and smoke:
  [36642794309](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/36642794309);
- Cloudflare version:
  `fea1642f-8b45-4801-89ae-d2a9dca554a6`;
- client asset: `assets/index-8clesHre.js`;
- deployed `index.html` SHA-256:
  `8f7da07d43d096de68adde373597d3f337ff46ec07557e429977cfa114bc16b1`;
- build inputs: `application`, `oci-private-relay`, aircraft photos `true`,
  plausible routes `true`, orbital catalog `true`;
- orbital KV/Cron: namespace `59178d55418247c4bab473b52a5dc07d`,
  schedule `17 */2 * * *`;
- current bootstrap: schema `1`, 156 records, retrieval
  `2026-09-29T18:52:12.000Z`, digest
  `f6183329084286f4fbb5cdfcea16e827e751569e7d5919d9e8222eadf95f017d`;
- orbital enrichment: manifest `2026-09-29-v1`, exact reviewed NORAD
  `20580`/HST and `25544`/ISS identities, two immutable NASA JPEGs totaling
  `95,457` bytes;
- publication recovery: source
  [`7899c992`](https://github.com/vasilyevstan/LiveTrafficStan/commit/7899c99212f01bb56489033fc9cd442178df7ea0)
  deployed in
  [36616140867](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/36616140867)
  with a stable project identity, independent coordinator schema, reviewed
  `v2` coordinator, and the current bootstrap; the first successful KV
  publication stays open in #162;
- orbital feature, infrastructure, hardening, and release PRs:
  [#164](https://github.com/vasilyevstan/LiveTrafficStan/pull/164),
  [#165](https://github.com/vasilyevstan/LiveTrafficStan/pull/165),
  [#171](https://github.com/vasilyevstan/LiveTrafficStan/pull/171), and
  [#173](https://github.com/vasilyevstan/LiveTrafficStan/pull/173);
- orbital visibility fix, ancestry sync, and release PRs:
  [#178](https://github.com/vasilyevstan/LiveTrafficStan/pull/178),
  [#179](https://github.com/vasilyevstan/LiveTrafficStan/pull/179), and
  [#180](https://github.com/vasilyevstan/LiveTrafficStan/pull/180);
- primary ORBITS/status feature, ancestry sync, and release PRs:
  [#187](https://github.com/vasilyevstan/LiveTrafficStan/pull/187),
  [#188](https://github.com/vasilyevstan/LiveTrafficStan/pull/188), and
  [#189](https://github.com/vasilyevstan/LiveTrafficStan/pull/189);
- compact controls, ancestry sync, and release PRs:
  [#195](https://github.com/vasilyevstan/LiveTrafficStan/pull/195),
  [#196](https://github.com/vasilyevstan/LiveTrafficStan/pull/196), and
  [#197](https://github.com/vasilyevstan/LiveTrafficStan/pull/197);
- exact-NORAD purpose/image feature, ancestry sync, and release PRs:
  [#212](https://github.com/vasilyevstan/LiveTrafficStan/pull/212),
  [#213](https://github.com/vasilyevstan/LiveTrafficStan/pull/213), and
  [#214](https://github.com/vasilyevstan/LiveTrafficStan/pull/214);
- distinct vessel/orbital symbol feature, ancestry sync, and release PRs:
  [#218](https://github.com/vasilyevstan/LiveTrafficStan/pull/218),
  [#219](https://github.com/vasilyevstan/LiveTrafficStan/pull/219), and
  [#220](https://github.com/vasilyevstan/LiveTrafficStan/pull/220);
- fail-closed propagation/admission smoke feature, ancestry sync, and release
  PRs:
  [#222](https://github.com/vasilyevstan/LiveTrafficStan/pull/222),
  [#223](https://github.com/vasilyevstan/LiveTrafficStan/pull/223), and
  [#224](https://github.com/vasilyevstan/LiveTrafficStan/pull/224);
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
- fresh-profile primary-control acceptance: one ORBITS toggle beside Aircraft
  and Ships, one same-origin enable request, zero browser CelesTrak requests,
  matching Operations/status summaries, focus-safe **VIEW**, one canvas,
  `LIVE / 4 aircraft / 33 ships shown`, four visible aircraft markers, a 16 px
  medium-width panel gap, and 390x844/390x568 layout acceptance;
- deterministic tests and the clean local production build separately proved
  the one-pass branch and focus transfer from **VIEW** to COSMOS 2550;
- the first orbital-enrichment deployment
  [36627068064](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/36627068064)
  deployed healthy application/orbital/enrichment assets but exposed the
  recurrent aircraft-only private-relay `502`; a supported diagnostic reboot
  restored real JSON and the exact-source canonical rerun passed without
  rollback or provider/privacy change;
- cache-disabled production acceptance made zero enrichment-image requests
  before selection, exactly one same-origin validated fetch each for Hubble
  and ISS, reused one ISS Blob URL in details and tooltip, retained truthful
  fallback for an exact rocket body, and made no NASA browser request;
- production symbol acceptance retained one MapLibre canvas through
  Light-to-Dark restoration and responsive resize. The live Helsinki view
  rendered 11 vessels across generic, cargo, tanker, and passenger source
  classes while all nine generated vessel images remained installed. Whole-
  world ORBITS rendered 156 modeled source features through a symbol layer
  with all four orbital images installed, one same-origin catalog request,
  zero browser CelesTrak requests, visible attribution, touch drag, and bounded
  390x844/390x568 controls;
- the matching relay release is
  `18082a1e78d5bb9b0c2565f1fe82ae675e1cc9a8`, with
  `1f9a2fd322f141fe761d3bf00113e1ab60526e6c` retained as rollback. A direct
  production proof returned real aircraft JSON, then marked local
  `503 Retry-After: 20` with
  `X-LiveTrafficStan-Relay-Status: admission`, then real JSON after the
  advised wait;
- rendered route acceptance: selecting live `BTI877` made exactly one route
  request and rendered TLL to BCN; a later aircraft refresh made no second
  route request; selecting live `FIN7DE` rendered HEL to TLL; one MapLibre
  canvas and zero horizontal overflow remained at 1280 and 390x844;
- aircraft transport acceptance remains an exact-release
  `200 application/json` response after any bounded marked local admission;
- selected-aircraft photo acceptance: selection made zero photo requests,
  stable hover made exactly one, and the same exact source appeared in the
  already-open details panel without another request.

The public `X-LiveTrafficStan-Release` header identifies the running
application source.

Reliable ADSB.lol delivery through the private relay in #11 and the Cloudflare
permission blocker #130 are delivered; the recurrent guest/network recovery in
#174, Worker propagation retry in #134, relay admission smoke starvation in
#221, and symbol redesign in #210 are closed. Remaining explicit external work
includes airport-board authorization in #46. Issue #44 was superseded by the
truthfully labeled credential-free plausible-route scope; #114 and #140 are
delivered by the reviewed exact-IMO details/hover manifest; #155 delivered
automatic selected-aircraft route lookup and the compact result card. #193
delivered the reviewed orbital purpose/image slice. #162 is production-active
but remains open for first successful scheduled KV
publication plus physical iOS/Android/FPS evidence; optional globe projection
is separate in #163.

Version-controlled repository documents remain the canonical technical source:
[`docs/`](https://github.com/vasilyevstan/LiveTrafficStan/tree/main/docs).
