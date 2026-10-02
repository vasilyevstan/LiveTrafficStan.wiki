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
  coverage. The released palette is maritime blue; cargo/container, passenger,
  tanker, and tug use coarse line art, and the passenger/ferry outline no
  longer resembles an hourglass. Deterministic 26 CSS px / DPR 1 morphology
  checks measured maximum pairwise IoU `0.74813`, minimum normalized symmetric
  difference `0.25187`, and a 5 CSS px minimum identity-feature thickness.
- Full-canvas traffic scope following settled pan, zoom, rotation, pitch,
  Center, and resize, with a 30 km initial/Home/Center framing and truthful
  100 km eligibility boundary.
- A default-off ORBITS layer over the curated CelesTrak `visual`, `stations`,
  `weather`, `gnss`, and `science` groups. The immutable schema-2 bootstrap
  contains 462 records: 369 payloads, 91 rocket bodies, and 2 debris objects.
  Current safe positions are modeled locally with SGP4. Raw settled zoom
  selects stable `displayOrder` tiers of 192 below zoom 2, 384 from zoom 2
  through below zoom 4, and all matching safe positions from zoom 4, with one
  explicit selected exception. **VIEW** opens the existing Operations More
  disclosure; separate Nearby and complete Catalog views add local exact
  search, type/source-group filters, truthful counts, and 20-row paging without
  another request or camera move. The collapsed summary reports rendered
  in-map objects plus next-90-minute passes, and says **PASSES UPDATING** while
  a compatible prediction is pending. Exact reviewed Hubble and ISS identities
  use larger `HUBBLE` and `ISS` labels in the existing point layer. The layer
  remains explicitly modeled data, not live telemetry or optical visibility.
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

Current production, including live-traffic recovery, physical vessel sizing,
the bounded Starlink child layer, and expanded vessel-photo coverage:

- deployed application source:
  [`bba0bf4f`](https://github.com/vasilyevstan/LiveTrafficStan/commit/bba0bf4f7a69939e3c07fbeb24470fa959f6f20a);
- protected deployment and smoke:
  [36997443034](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/36997443034),
  successful attempt 3;
- current restored Cloudflare version:
  `146e74df-c960-4a41-bc0c-6d5b9fa0d660`;
- coordinated release:
  [#262](https://github.com/vasilyevstan/LiveTrafficStan/pull/262) Resume Live,
  [#263](https://github.com/vasilyevstan/LiveTrafficStan/pull/263) physical
  vessel scale,
  [#264](https://github.com/vasilyevstan/LiveTrafficStan/pull/264) safe
  Starlink activation,
  [#265](https://github.com/vasilyevstan/LiveTrafficStan/pull/265) eight
  exact-IMO photos,
  [#266](https://github.com/vasilyevstan/LiveTrafficStan/pull/266) ancestry,
  and [#267](https://github.com/vasilyevstan/LiveTrafficStan/pull/267)
  release;
- orbital KV/Cron: namespace `59178d55418247c4bab473b52a5dc07d`,
  schedule `17 */2 * * *`;
- immutable schema-2 bootstrap:
  `curated-2026-09-30-v1`, 462 records (`369 PAY`, `91 R/B`, `2 DEB`),
  239,460 bytes, canonical digest
  `5cb57fdeaa99dc585dc6c16e1548aa6e5bd05217f23b28c6ae205b96ee70bde6`,
  file SHA-256
  `9716c21b171085c66f48f57396aec745917e7f30211dc48f4f4f94d3687d6159`;
- immutable Starlink sample:
  `starlink-2026-10-02-v1`, 150 records from 11,125 validated GP/SATCAT
  records, digest
  `16233efe565c8f07f079ae4ad321219ae756931679d167fb2a3f2f52bf5a81d4`;
- vessel photos: generation `2026-10-02-v1`, eight exact IMO entries,
  951,872 bundled bytes;
- protected rollback/restoration:
  [36998162009](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/36998162009)
  to the predecessor and
  [36998245095](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/36998245095)
  back to exact current `main`;
- literal catalog route: default/predecessor requests receive the newest valid
  schema 1, while the exact fixed vendor `Accept` receives schema 2; each
  representation has its own ETag and conditional `304`, responses use
  `Vary: Accept`, the other representation's validator returns `200`, and the
  internal same-refresh publication bundle is never exposed;
- one successful scheduled refresh validates all five fixed source groups,
  derives the exact visual schema-1 member before cross-group winner
  substitution, and publishes both public representations through one final
  write to the schema-2 KV key. The retained v1 KV key and immutable v1/v2
  visual assets remain read-only rollback candidates;
- exact-release Chrome 154 acceptance passed 27/27 checks: zero startup
  catalog requests, one negotiated same-origin request after enable, zero
  browser CelesTrak requests, 450 safe modeled positions shown as 192/384/450
  across the three raw-zoom tiers, all 24 Catalog pages, selected-exception
  NORAD `23802` without camera movement, unavailable-position NORAD `69123`,
  style restoration, 390x844/390x568 reachability and trusted touch, one map,
  one orbital worker, and independent aircraft/marine operation;
- unchanged-tree 512-record performance: search p95 `1.9 ms` desktop /
  `5.6 ms` at 4x CPU, filters `1.5 / 6.8 ms`, position tick `3.1 ms`,
  prediction `478.7 ms`, latest acknowledgement `15.7 ms`, zero tasks over
  50 ms, and a 602.74-second bounded soak.

The current release additionally proved **Resume live** with four aircraft and
28 ships from one `34 NM` request, 27 exact production vessel features ordered
from 60 m / 22.97 CSS px to 213 m / 37.14 px, all eight same-origin exact-IMO
photos plus both unavailable states, and the complete 150-record Starlink
experience. STARLINK made one same-origin request and zero browser CelesTrak
requests, reached all eight pages, retained one canvas/one active physical
orbital worker, restored theme state, and passed 390x568 trusted touch without
browser diagnostics.

The ordinary `2026-10-02T12:17Z` Cron occurred before the Starlink row's exact
`20:40:03Z` boundary. At `12:17:59.818Z`, the route still served the identical
bootstrap source, retrieval/publication times, 11,125-record population,
150-record sample, digest, and weak ETag. That unchanged generation is the
expected pre-boundary result.

The first eligible ordinary `22:17Z` Cron then published the replacement
without a manual scheduler or provider invocation. The first strictly
post-`22:18Z` observation, requested at `22:19:00.327863Z`, returned
`source=kv` for exact release `bba0bf4f...`: GP retrieval
`22:18:01.730Z`, SATCAT retrieval/publication `22:18:02.211Z`, serve time
`22:19:00.626Z`, population 11,125, sample 150, and digest/weak ETag
`3cd7476fd7d42aed1772a85d4f81c27322c73b088bf58ff217e39454f425f0d7`.

Exact production Chrome `154.0.8037.59` follow-up acceptance retained one
MapLibre canvas and reported `ORBITS · 192 SHOWN · 0 PASSES ≤90M` in the
measured world view. The 454 safe current orbital features contained exactly
two reviewed labels, `HUBBLE` and `ISS`; the browser made one same-origin
catalog request only after enable, zero CelesTrak requests, no theme-change
refetch, and no long task over 50 ms. Initial desktop, desktop Center, and
mobile Center matched the exact 30 km camera fit with zero zoom delta; the
complete canvases remained 71.63 km and 76.34 km from Home, one deterministic
`34 NM` request served all states, and six aircraft rendered.

![Production maritime-blue vessel symbols](https://github.com/user-attachments/assets/68548ff8-3f22-4fa8-931b-edc6106caff4)

![Production orbital world view with ISS and Hubble labels](https://github.com/user-attachments/assets/7856dd36-aca9-4d25-981f-5d75bdfea302)

![Production 30 km Home framing](https://github.com/user-attachments/assets/be5394ed-daa5-4495-b6b4-1030e831f7e2)

The first ordinary atomic publication was retrieved at
`2026-10-01T02:17:32.034Z`. Schema 2 served from `kv` with 462 records
(`369 PAY`, `91 R/B`, `2 DEB`) and digest/ETag identity
`ef7abc9080efe0ec338b1b0e516c54b27c75cd8dfb4239fa1f944f16fbbeb443`.
Same-refresh schema 1 served from `kv` with 156 records and digest/ETag
identity
`018ee9ff6c9c161485f37f5a22cfaa5a6fdd2524a4ae7fc49a12947c4478e2e5`.
Both had their own conditional `304`, distinct ETags, cross-representation
conditional `200`, exact visual-population agreement, `Vary: Accept`, and no
exposed internal envelope. All verifier checks passed at
`2026-10-01T02:25:11.854Z`. The weak ETags were respectively
`W/"ef7abc9080efe0ec338b1b0e516c54b27c75cd8dfb4239fa1f944f16fbbeb443"`
and
`W/"018ee9ff6c9c161485f37f5a22cfaa5a6fdd2524a4ae7fc49a12947c4478e2e5"`.
The `00:17` schedule correctly returned `not-due` just before the prior gate
opened at `2026-10-01T00:17:35.578Z`; the ordinary `02:17` schedule published
without manual refresh or browser/on-demand provider work.

The protected rollback/restoration record is:

- protected schema-1 rollback run `36807920596`, activated version
  `2891a8b4-8111-4d7c-be93-1d355ebdf289`;
- schema-2 restoration run `36808295755`, restored version
  `83b98933-a609-405e-b07c-3e4f4ded46e8`.

The current map follow-up can be rolled back byte-exactly to source
`538edd25afa49f62c13e93745b322099f662791d` and recorded version
`83b98933-a609-405e-b07c-3e4f4ded46e8`.

The public `X-LiveTrafficStan-Release` header identifies the running
application source. Broader orbital purpose/image coverage remains separately
tracked and must stay exact-identity reviewed; the application does not infer
purpose, mission, operator, or imagery. Physical iOS Safari and Android Chrome
were unavailable for this release evidence and are not claimed. Airport-board
authorization remains explicitly blocked in
[#46](https://github.com/vasilyevstan/LiveTrafficStan/issues/46).

Version-controlled repository documents remain the canonical technical source:
[`docs/`](https://github.com/vasilyevstan/LiveTrafficStan/tree/main/docs).
