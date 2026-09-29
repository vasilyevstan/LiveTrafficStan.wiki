# Product and V1.6.0 Scope

## Product goal

LiveTrafficStan gives a quick, honest view of current air and significant
marine traffic. The settled visible map defines the traffic area; optional
search, static context, clustering, and weather add information without
becoming new traffic providers or implying unavailable operations.

The product favors trustworthy fields, explicit provenance, privacy, and a
small operational surface over speculative enrichment or a broad tracking
platform.

## V1.6.0 user flow

1. Open at the configured Tallinn fallback.
2. Optionally use one rounded browser location as session Home.
3. Navigate by decimal coordinates or an explicitly submitted Photon place
   search.
4. Pan, zoom, rotate, or pitch; after movement settles, the full canvas becomes
   the active traffic footprint.
5. If the enclosing query would exceed 100 km, traffic and observations pause
   truthfully until the view becomes eligible.
6. Use **Center** to return to session Home.
7. Use compact **Operations** for Center, Aircraft, Ships, Orbits, recovery,
   discovery, contextual layers, and provenance.
8. Use compact **Location & Settings** for the single location field,
   Auto/Light/Dark, Trails, browser location, history, preferences, sharing,
   reset, and application state. Opening either **More** closes the other
   without losing typed search state.
9. Search current aircraft or vessels locally, apply vessel filters, and inspect
   live details and observed trails. Selection keeps the same eligible marker
   rendered and leaves the camera unchanged through live source updates.
10. On a fine pointer, hover for a short summary. Aircraft show
    callsign/type/registration and, after a 500 ms dwell, may load one direct
    exact-ICAO24 Planespotters photo. Vessels show name/flag/AIS destination
    and, after the same dwell, may load one bundled reference photo only for a
    reviewed checksum-valid exact IMO.
11. Read request-free country allocation in selected details and vessel speed
    in km/h and knots. When a selected live vessel has one of the five reviewed
    exact IMOs, inspect its bundled historical reference photo and visible
    source/license/change caveat.
12. Select an eligible live aircraft to request one callsign-based ADSB.lol/VRS
    standing-data route and show the compact result directly below its heading.
    Treat a plausible result as context, never as a filed plan, schedule,
    date-specific departure/arrival, diversion, or operational status. If the
    provider fails, wait until the displayed cooldown ends; the app does not
    retry automatically.
13. Optionally enable ORBITS, inspect modeled objects and crossings, and select
    exact current Hubble or ISS identities for reviewed NASA-sourced purpose
    and one validated same-origin photograph. Other objects remain explicitly
    unenriched; imagery never implies live telemetry or optical visibility.
14. Optionally enable ports, airports, separate AIR/SEA clusters, or METAR/SPECI
   observations.
15. Optionally enable private local history, enter a frozen historical range,
    scrub or play it at 0.5×/1×/2×/4×, and return to live in one action.
16. Choose Metric or aviation/nautical presentation and save allowlisted
    preferences without saving Home, search text, selection, or history.
17. Explicitly create a rounded share fragment for the current camera and
    supported controls. Opening a link does not save it.
18. Install the application shell. Offline startup never labels retained data
    live and never claims that external basemap tiles are cached.

## Included in V1.6.0

- Independent ADSB.lol and Digitraffic live providers.
- Provider-safe full-canvas viewport acquisition and exact polygon filtering.
- Coordinate entry and explicit-submit named-place search.
- One-shot rounded session-only browser location.
- Auto/Light/Dark themes with one MapLibre instance.
- Four aircraft silhouettes in five theme-aware altitude colors, distinct
  vessel hulls, a neutral selected halo, and a small red stopped marker only
  for a valid reported speed below one knot.
- Truthful fine-pointer hover summaries with safe text insertion; only the
  bounded aircraft-photo dwell or exact-IMO same-origin vessel-photo dwell may
  add an image request.
- Bundled offline ICAO24/MMSI country allocation in selected details.
- Vessel speed in both km/h and knots.
- Exact reported `Sailing vessel` and `Pleasure craft` yacht treatment with
  distinct silhouettes and moving/fresh/length eligibility; Digitraffic's
  Class A-only source still excludes many smaller Class B yachts.
- Property-safe incremental MapLibre source updates that preserve selected
  markers, halos, identity, details, trails, and exact camera state.
- Operations and Location & Settings panels with native mutually exclusive
  disclosures, one vertical scroll owner per open body, bounded mobile
  obstruction, urgent-action promotion, and deterministic focus return. The
  duplicate traffic legend is omitted while existing non-color labels retain
  the same meaning.
- Local aircraft and vessel discovery; typed vessel filters.
- Selected-aircraft static metadata with identity conflict protection.
- Optional pinned airport and generalized port context.
- Optional separate AIR/SEA clustering.
- Optional bounded AWC METAR/SPECI observations.
- Strict same-origin aircraft and weather Worker routes plus static asset cache
  rules and exact-SHA deployment workflow. Aircraft production uses a fixed
  private VPC Service/Tunnel/OCI relay with no public ingress or shared-egress
  fallback.
- A default-enabled plausible-route path that makes one direct credential-free
  ADSB.lol/VRS standing-data request for a newly selected eligible live
  aircraft. Exact normalized callsign identity, local great-circle
  plausibility, a 32 KiB response cap, and a bounded successful-route
  current-tab cache remain enforced. Hover, HISTORY, and same-flight position
  updates stay passive; manual refresh/retry respects provider `Retry-After` or
  a bounded local fallback cooldown.
- Production-enabled direct Planespotters aircraft photos through selected
  details or a 500 ms fine-pointer dwell, with exact ICAO24 lookup, unchanged
  returned URLs, mandatory credit/source link, and no image-byte persistence or
  proxying. A hover-loaded exact match is published to already-open matching
  details without another request.
- Five bundled historical vessel reference photos selected only by valid exact
  AIS IMO, with fixed Commons revisions, file-specific rights, visible
  attribution/change notices in selected details and stable fine-pointer
  tooltips, no runtime image provider, and no HISTORY or fallback image.
- A default-off 156-object modeled CelesTrak layer with exact SATCAT type,
  current SGP4 subpoints, local next-90-minute crossings, selected predicted
  track, compact status/result navigation, and one-map style continuity.
- Reviewed purpose and imagery for exact current Hubble NORAD `20580` and ISS
  NORAD `25544` identities only: compiled NASA-sourced purpose, two immutable
  NASA photographs validated before session Blob display, visible
  source/credit/rights context, no hover fetch, and truthful unavailable
  fallback for all unreviewed objects.
- Public Cloudflare Workers Free hosting with exact-main deployment smoke and
  protected prior-version rollback/restoration.
- Configurable selected trails with deterministic memory bounds.
- Explicit opt-in, origin-local IndexedDB history with bounded retention,
  provider provenance, deletion, quota/corruption handling, and cross-tab
  invalidation.
- Frozen-range historical playback while eligible live ingestion continues in
  the background.
- Versioned preferences, explicit share fragments, rounded camera restoration,
  reset, and metric or aviation/nautical presentation.
- Root-scoped installability, shell-only caching, truthful source-free offline
  fallback, explicit updates, current/predecessor cache handover, and
  retirement rollback.
- Honest missing, stale, expired, waiting, paused, unavailable, and coverage
  states.
- Protected feature-to-`dev` and `dev`-to-`main` delivery.

## Explicit non-goals and blockers

V1.6.0 does not include:

- login, accounts, analytics, or a user database;
- continuous location tracking or persisted Home coordinates;
- authoritative filed flight plans, date-specific schedules, diversion state,
  arrival/departure status, or operational intent; the displayed route is
  truthfully labeled **Plausible** standing-data context;
- broad, approximate, name/MMSI/fuzzy, sister-ship, class, or generic vessel
  photos beyond the five-file exact-IMO reviewed manifest;
- arrivals/departures boards without an authorized airport/time-window source;
- inferred routes, operators, port calls, boards, weather forecasts, or global
  coverage;
- account, cloud, shared, exported, or cross-device history;
- automatic URL sharing, persisted Home, persisted camera, persisted search, or
  persisted selection;
- cached live/provider responses or an offline OpenFreeMap basemap;
- a claim that retained historical observations are live while offline;
- a general application backend or open forward proxy;
- live satellite telemetry, powered ascent, operational reentry, impact,
  conjunction, hazard, illumination, or naked-eye visibility prediction;
- a full active/debris orbital catalog or globe projection in the current
  Mercator orbital release;
- inferred or broad orbital purpose/image coverage beyond the two exact
  current identities in the reviewed manifest;
- a claim that public providers offer an availability SLA.

The remaining external prerequisite is explicit:

- [#46 airport-board authorization](https://github.com/vasilyevstan/LiveTrafficStan/issues/46)

## Data-integrity principles

- Never infer an operator, vessel destination, port call, board, or weather
  state from movement or empty results. Never present a plausible standing
  route as a filed or date-specific operational route.
- Keep provider observation time, retrieval time, metadata age, and source age
  distinct.
- Interpolate only between observed positions and stop at the newest report.
- Let optional and live providers fail independently.
- Treat zero traffic or zero observations as bounded source output, not a
  global coverage claim.
- Never turn camera, theme, clustering, filtering, or static layers into an
  additional traffic scheduler.
- Keep modeled orbital objects separate from observed aircraft/vessel traffic
  and label element-based time, source, and limitations explicitly.
- Keep cluster IDs transient and outside application entity state.
- Preserve exact source, license, attribution, and immutable version decisions
  for every bundled dataset.

## Released production

The V1.6.0 product plus the later modeled-orbital activation is live at
<https://livetrafficstan.syntal.workers.dev>.

- deployed application source:
  [`96d67b6d`](https://github.com/vasilyevstan/LiveTrafficStan/commit/96d67b6da3e395be79acff27b47ad6dee34de309);
- canonical orbital-enrichment deployment and smoke:
  [36627748051](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/36627748051);
- Cloudflare version:
  `3d6c692e-1a29-4fa4-bbee-2ab5545d9d57`;
- aircraft delivery: `oci-private-relay`;
- orbital catalog: enabled, KV namespace
  `59178d55418247c4bab473b52a5dc07d`, Cron `17 */2 * * *`;
- compatible relay release:
  `1f9a2fd322f141fe761d3bf00113e1ab60526e6c`;
- rollback/restoration proof:
  [36488117751](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/36488117751) and
  [36488245592](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/36488245592);
- private-relay feature, ancestry-sync, and release PRs:
  [#149](https://github.com/vasilyevstan/LiveTrafficStan/pull/149),
  [#151](https://github.com/vasilyevstan/LiveTrafficStan/pull/151), and
  [#150](https://github.com/vasilyevstan/LiveTrafficStan/pull/150).
- automatic-route feature, ancestry-sync, and release PRs:
  [#156](https://github.com/vasilyevstan/LiveTrafficStan/pull/156),
  [#157](https://github.com/vasilyevstan/LiveTrafficStan/pull/157), and
  [#158](https://github.com/vasilyevstan/LiveTrafficStan/pull/158).
- primary ORBITS/status feature, ancestry-sync, and release PRs:
  [#187](https://github.com/vasilyevstan/LiveTrafficStan/pull/187),
  [#188](https://github.com/vasilyevstan/LiveTrafficStan/pull/188), and
  [#189](https://github.com/vasilyevstan/LiveTrafficStan/pull/189).
- compact-controls feature, ancestry-sync, and release PRs:
  [#195](https://github.com/vasilyevstan/LiveTrafficStan/pull/195),
  [#196](https://github.com/vasilyevstan/LiveTrafficStan/pull/196), and
  [#197](https://github.com/vasilyevstan/LiveTrafficStan/pull/197).
- real-mobile Operations correction, ancestry-sync, and release PRs:
  [#204](https://github.com/vasilyevstan/LiveTrafficStan/pull/204),
  [#205](https://github.com/vasilyevstan/LiveTrafficStan/pull/205), and
  [#206](https://github.com/vasilyevstan/LiveTrafficStan/pull/206).
- exact-NORAD purpose/image feature, ancestry-sync, and release PRs:
  [#212](https://github.com/vasilyevstan/LiveTrafficStan/pull/212),
  [#213](https://github.com/vasilyevstan/LiveTrafficStan/pull/213), and
  [#214](https://github.com/vasilyevstan/LiveTrafficStan/pull/214).
