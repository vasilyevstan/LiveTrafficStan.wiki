# Product and V1.6.0 Scope

## Product goal

TrackStan gives a quick, honest view of current air and significant
marine traffic. The settled visible map defines the traffic area; optional
search, static context, clustering, and weather add information without
becoming new traffic providers or implying unavailable operations.

The product favors trustworthy fields, explicit provenance, privacy, and a
small operational surface over speculative enrichment or a broad tracking
platform.

## Exact-object and Earth context

The Share arrow beside X publishes a 24-hour public aircraft/vessel/satellite
identity link, not a promise of the same current position. A validated satellite
link enables ORBITS for that session unless an explicit choice wins; ordinary
startup, saved preferences, filters and Home stay unchanged. No outside
identifier lookup is added. Explicit Return from View from here retains its
originating satellite while that model remains valid; newer navigation and
automatic/error exits do not revive it. Subdued local day/night shading on
wide Earth and View from here follows displayed time and Pause, without a new
control/provider or a spacecraft-lighting/optical-visibility claim.
[Usage](Map-Navigation-Location-and-Themes#share-this-exact-object-553)
and [bounds](Configuration#earth-daynight-context-563) define the scope.

Share inside **View from here** (#587) instead requests automatic entry at
the same satellite's valid current modeled eye. It is not sender-time or
look-offset replay. Auto-only, exact-owner/model qualification, finite
startup and later manual intent remain authoritative. There is no new
endpoint, provider, scheduler, persistence or global satellite discovery.

## Lightweight map detail

Ordinary top-down views expose existing-vector land-use areas, rail
corridors, earlier Light street names, retained Dark urban shading and
ranked named station/ferry/civic context. No relief switch or tilt is needed;
source availability and native label collisions still limit detail. These
are static map labels, not live selectable objects or a complete directory.

The default Light/Dark maps automatically distinguish five more existing
land-cover classes and show approximate source/level-backed 3D buildings
at close zoom. Unknown/default heights stay flat. Session-only RELIEF
starts on for coarse regional hillshade; switching off lasts this session
and reload/Reset restores on.
It is not geometric terrain, a survey, bathymetry or navigation guidance.
One map and the full-canvas 100km traffic eligibility contract remain;
there is no additional renderer, dependency, provider scheduler or stored
location. [Usage and source boundaries](Map-Navigation-Location-and-Themes#ordinary-top-down-detail-522)
and [current release evidence](Release-Operations#ordinary-top-down-detail-522)
describe what is actually available.

## V1.6.0 user flow

1. Open at browser-derived Home when native permission and acquisition allow
   it; otherwise retain the configured Tallinn fallback.
2. Use **Settings -> Use location** for explicit permission or acquisition retry.
3. Navigate by decimal coordinates or an explicitly submitted Photon place
   search.
4. Pan, zoom, rotate, or pitch; after movement settles, the full canvas becomes
   the active traffic footprint.
5. If the enclosing query would exceed 100 km, traffic and observations pause
   truthfully until the view becomes eligible.
6. Use the always-visible **Center** button in the main dock to return to
   session Home without another GPS request.
7. Desktop keeps its incumbent rail. Phones use **Center, Layers, Find,
   In view, Settings**, with Aircraft/Ships/ORBITS switches in Layers. The
   floating card keeps traffic counts and Provider details visible.
8. Use **Settings** for Appearance (Auto/Light/Dark and
   Trails), browser location, history, preferences, sharing, reset and application state.
   Its Find button opens the same desktop/mobile input and retained draft.
   One expanded task/full inspector retains compact selection. Details/Back
   restores its query/scroll; X actually deselects.
9. Type into one Find input for objects, places or coordinates, with no class/
   scope picker. Typing stays local; Search explicitly includes compatible
   online sources and static catalogs, never automatic ORBITS or per-row
   positions. Registry flags are not physical locality. Ship Locate remains
   explicit, and aircraft last-report navigation needs original position age.
   Keep map filters separately in Layers, and inspect
   live details and observed trails. Selection keeps the same eligible marker
   rendered and leaves the camera unchanged through live source updates.
10. On a fine pointer, hover for a short summary. Aircraft show
    callsign/type/registration and, after a 500 ms dwell, may load one direct
    exact-ICAO24 Planespotters photo. Vessels show name/flag/AIS destination
    and, after the same dwell, use a reviewed bundled IMO picture or bounded
    Open Waters IMO/MMSI lookup.
11. Read request-free country allocation in selected details and vessel speed
    in km/h and knots. When a selected live vessel has one of the eight reviewed
    exact IMOs, inspect its bundled historical reference photo and visible
    source/license/change caveat. Other number matches retain a separate
    provider-match/reassignment caveat and individual Commons rights.
12. Select an eligible live aircraft to request one callsign-based ADSB.lol/VRS
    standing-data route and show the compact result directly below its heading.
    Treat a plausible result as context, never as a filed plan, schedule,
    date-specific departure/arrival, diversion, or operational status. If the
    provider fails, wait until the displayed cooldown ends; the app does not
    retry automatically.
13. Optionally enable ORBITS, inspect deterministic raw-zoom tiers, switch
    between Nearby and complete Catalog views, search or filter the complete
    local snapshot, and select a safe object without moving the camera. Exact
    current Hubble or ISS identities retain reviewed NASA purpose and imagery.
    Terra, Aqua, Midori II, ALOS-2, Hitomi, XRISM and ACS3 add description-only
    records. Unreviewed objects remain explicit; imagery never implies live telemetry
    or optical visibility. ORBITS includes the deterministic 512-record
    shell-balanced Starlink sample without a separate child switch; the route also retains
    the 150-record systematic representation for predecessor clients.
    Separately labeled Starlink service context does not infer an individual
    mission or operational status.
14. Optionally enable ports, airports, separate AIR/SEA clusters, or METAR/SPECI
    observations. Select an airport and explicitly **Load board** for
    AeroDataBox arrivals/departures. Switch direction locally; retry/reload
    only when needed within the shared free allowance.
15. Optionally enable private local history, enter a frozen historical range,
    scrub or play it at 0.5×/1×/2×/4×, and return to live in one action.
16. Choose Metric or aviation/nautical presentation and save allowlisted
    preferences without saving Home, search text, selection, or history.
17. Explicitly create a rounded share fragment for the current camera and
    supported controls. Opening a link does not save it.
18. Install the application shell. Offline startup never labels retained data
    live and never claims that external basemap tiles are cached.

## Included in V1.6.0

- Independent aircraft and marine lifecycles; useful Digitraffic reception
  complemented by AISStream and Open Waters without duplicate MMSI hulls.
- Provider-safe full-canvas viewport acquisition and exact polygon filtering.
- Coordinate entry and explicit-submit named-place search.
- Canvas-focused F/Find and C/Center through their existing available actions.
- A native approximate center scale and session-only two-point surface ruler
  for explicit Flat/top-down safe local views; bounded geometry, no bearing,
  route, ETA, clearance or navigation-safety claim.
- Reported aircraft squawk restricted to four ASCII octal digits in live/new
  history/display projections; malformed optional codes do not reject the
  aircraft or rewrite legacy stored observations.
- One-shot rounded session-only browser location.
- Auto/Light/Dark themes with one MapLibre instance.
- Four aircraft silhouettes in five theme-aware altitude colors, distinct
  vessel hulls, a neutral selected halo, and a small red stopped marker only
  for a valid reported speed below one knot.
- Truthful fine-pointer hover summaries with safe text insertion and bounded
  500 ms photo dwell. Selected aircraft/vessels also start one automatic
  attempt; cache, cancellation and failures remain independent of traffic.
- Bundled offline ICAO24/MMSI country allocation in selected details and small
  upright MMSI-country vessel badges; no external flag service or registry claim.
- Vessel speed in both km/h and knots.
- Exact reported `Sailing vessel` and `Pleasure craft` yacht treatment with
  distinct silhouettes, known length from 8 m, the normal speed selector and
  two-minute stale/ten-minute expiry rules; Any includes stopped/unknown speed.
  Supplemental Class B reception is best effort; class alone does not establish
  yacht type/length or guarantee a particular vessel.
- Property-safe incremental MapLibre source updates that preserve selected
  markers, halos, identity, details, trails, and exact camera state.
- A compact floating status card, Settings navigation, right desktop rail and
  mobile bottom dock with native mutually exclusive disclosures, one vertical
  scroll owner per open body, bounded mobile
  obstruction, urgent-action promotion, and deterministic focus return. The
  duplicate traffic legend is omitted while existing non-color labels retain
  the same meaning.
- Local aircraft and vessel discovery; typed vessel filters.
- Complete loaded static/orbital catalog discovery and bounded received
  marine metadata; explicit free outside-view aircraft/ship lookup with
  fixed POST privacy, no fake traffic/history and truthful position clocks.
- Selected-aircraft static metadata with identity conflict protection.
- Optional pinned airport and generalized port context.
- Explicit on-demand AeroDataBox airport boards with reported status,
  UTC/local event clocks, codeshare labels and visible attribution. Missing
  source-update time and coverage remain explicit. Boards do not match or
  change live traffic, and no flight archive or automatic refresh is added.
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
- Eight bundled historical vessel reference photos selected only by valid exact
  AIS IMO, with fixed Commons revisions, file-specific rights, visible
  attribution/change notices in selected details and stable fine-pointer
  tooltips, no runtime image provider, and no HISTORY or fallback image.
- A default-off curated CelesTrak layer over fixed `visual`, `stations`,
  `weather`, `gnss`, and `science` groups. The immutable schema-2 bootstrap
  contains 462 objects (`369 PAY`, `91 R/B`, `2 DEB`). It provides exact
  SATCAT type, current SGP4 subpoints, local next-90-minute crossings,
  selected predicted track, 192/384/all raw-zoom display tiers, complete local
  search/exact filters/20-row paging, selected exceptions, truthful counts,
  and one-map/one-worker style continuity.
- Reviewed exact-identity orbital context in manifest `2026-10-07-v1`:
  nine official mission-purpose records and one separately labelled Wikidata
  CC0 community-metadata record for COSMOS 1953. Two immutable NASA photographs
  depict exact Hubble NORAD `20580` and ISS NORAD `25544` only, with byte/hash
  validation before session Blob display and visible source/credit/rights.
  The other eight reviewed records have no image in this manifest; this is
  image unavailability, not a claim that no photograph exists. Separate
  constellation context does not infer an individual object's purpose or
  status. No hover fetch or inferred context for unreviewed objects.
- A bounded Starlink sample included whenever default-off ORBITS is enabled,
  without a separate switch, with an immutable 11,125-record source
  inventory, a deterministic 512-record shell-balanced representation with
  four exact 128-record inclination quotas, and a retained 150-record
  systematic compatibility representation. It keeps owner-qualified selection
  IDs, separate MapLibre sources/layers, one shared physical orbital worker,
  complete local paging, a 12-hour coordinator row, and zero
  browser-to-CelesTrak requests.
- A collapsed In view panel below desktop Settings, also available directly
  from the phone dock's **In view** action. Current aircraft and exact-NORAD orbital
  rows use local search, 20-row pages, honest shown/total/unavailable states and
  ordinary selection; panel actions do not fetch or move the camera.
  Ships uses a separate capped top-20 Longest/Deepest draught shortlist,
  not every vessel. Existing filters apply, missing measurements are not
  inferred, and ranking does not cap or otherwise change the map population.
- Resume Live recovery for retained HISTORY, over-wide, or tilted views, plus
  valid AIS-length vessel scaling after normalization of all nine silhouette
  contours to the same source span.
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

Free Cloudflare Web Analytics on `trackstan.xyz` provides aggregate visits,
page views and performance reporting, as delivered in #440/#448. It does not
measure unique people or add application accounts. See
[Configuration](Configuration) for origin/geographic scope and the actual
third-party beacon and network-data privacy boundary.

V1.6.0 does not include:

- application login, user accounts, a user database, session replay or custom
  analytics events;
- continuous location tracking or persisted Home coordinates;
- aircraft-to-board association or authoritative filed plans, schedules,
  diversion state or operational intent inferred from the **Plausible**
  standing-data route; separately reported airport-board rows are not that match;
- broad, approximate, name-based, fuzzy, sister-ship, class or generic vessel
  photos; bounded exact-IMO/ordinary ship-station MMSI provider matches remain
  supported after the eight reviewed bundled photos take priority. Provider
  matches are not verified hull identity; historical-reference, MMSI
  reassignment and individual image-rights caveats remain;
- arrivals/departures boards without an authorized airport/time-window source;
- inferred routes, operators, port calls, boards, weather forecasts, or global
  coverage;
- account, cloud, shared, exported, or cross-device history;
- automatic URL sharing, persisted Home, persisted camera, persisted search, or
  persisted selection;
- service-worker-cached live/provider responses or an offline OpenFreeMap basemap;
- a claim that retained historical observations are live while offline;
- a general application backend or open forward proxy;
- live satellite telemetry, powered ascent, operational reentry, impact,
  conjunction, hazard, illumination, or naked-eye visibility prediction;
- a full active/debris orbital catalog, a full Starlink constellation display,
  terrain/cloud rendering or 3-D orbital altitude geometry; native automatic
  globe and the Flat alternative are now delivered separately in #163;
- inferred or unreviewed object-specific orbital purpose, community facts
  or imagery beyond the exact-identity reviewed manifest; its ten context
  records do not expand imagery beyond the two photographed identities;
- a physical iOS Safari or Android Chrome acceptance claim for the curated
  orbital release; the available Chrome DPR/touch evidence is explicitly
  emulation, not a physical-device pass;
- a claim that public providers offer an availability SLA.

The former [#46 airport-board access dependency](https://github.com/vasilyevstan/LiveTrafficStan/issues/46)
is resolved and the bounded feature is released. The separate #386 In view
drawer and automatic Starlink inclusion are also delivered; see
[Release Operations](Release-Operations) for the actual runtime SHA, preserved
inputs and qualified browser evidence.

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

Complementary global marine coverage is deployed and verified. All protected
activation/rollback stages passed smoke; [Release Operations](Release-Operations)
records actual source, browser and compatible-history rollback evidence.

- deployed application source:
  [`65eb71ba`](https://github.com/vasilyevstan/LiveTrafficStan/commit/65eb71bad7b873c7980096f6e92a477e76fd6102);
- protected deployment (full smoke passed):
  [37247800498](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/37247800498);
- Cloudflare version:
  `5c6538ce-7fde-44ac-b288-e005f8d3d67b`;
- marine: Digitraffic plus shared AISStream/Open Waters, with exact-MMSI
  fusion, original-source attribution and bounded best-effort coverage;
- atlas basemap: richer water, vegetation, roads and close-up footprints in
  both themes, without changing the compact controls, source data, traffic
  semantics or camera. Terrain, globe mode and geometric 3D buildings are
  separate from that atlas pass; native globe was delivered later in #163;
- aircraft delivery: `oci-private-relay`;
- orbital catalog: enabled, KV namespace
  `59178d55418247c4bab473b52a5dc07d`, Cron `17 */2 * * *`;
- immutable schema-2 bootstrap:
  `curated-2026-09-30-v1`, 462 records, 239,460 bytes, canonical digest
  `5cb57fdeaa99dc585dc6c16e1548aa6e5bd05217f23b28c6ae205b96ee70bde6`,
  file SHA-256
  `9716c21b171085c66f48f57396aec745917e7f30211dc48f4f4f94d3687d6159`;
- catalog compatibility: the literal `/api/orbits/catalog` route defaults to
  the newest valid schema 1 and serves schema 2 only for the exact fixed vendor
  `Accept`; representation-specific ETags/304s, `Vary: Accept`,
  cross-representation `200`, one atomic same-refresh bundle, retained v1
  KV/assets, and zero browser CelesTrak requests are preserved;
- current aircraft relay release:
  `18082a1e78d5bb9b0c2565f1fe82ae675e1cc9a8`, with
  `1f9a2fd322f141fe761d3bf00113e1ab60526e6c` retained for relay rollback;
- coordinated vessel-symbol and curated-orbital PRs:
  [#231](https://github.com/vasilyevstan/LiveTrafficStan/pull/231),
  [#232](https://github.com/vasilyevstan/LiveTrafficStan/pull/232),
  [#233](https://github.com/vasilyevstan/LiveTrafficStan/pull/233),
  [#234](https://github.com/vasilyevstan/LiveTrafficStan/pull/234), and
  [#235](https://github.com/vasilyevstan/LiveTrafficStan/pull/235);
- final admitted publication:
  retrieval `2026-10-01T02:17:32.034Z`; schema 2 from `kv`, 462 records
  (`369 PAY`, `91 R/B`, `2 DEB`), digest
  `ef7abc9080efe0ec338b1b0e516c54b27c75cd8dfb4239fa1f944f16fbbeb443`;
  same-refresh schema 1 from `kv`, 156 records, digest
  `018ee9ff6c9c161485f37f5a22cfaa5a6fdd2524a4ae7fc49a12947c4478e2e5`;
  verifier checks passed at `2026-10-01T02:25:11.854Z`;
- schema-1 rollback and schema-2 restoration:
  runs `36807920596` / `36808295755`, activated/restored versions
  `2891a8b4-8111-4d7c-be93-1d355ebdf289` /
  `83b98933-a609-405e-b07c-3e4f4ded46e8`;
- map follow-up release:
  maritime-blue vessel line art, compact rendered/pass counts, exact
  `HUBBLE`/`ISS` labels, and 30 km Home/Center framing through
  [#242](https://github.com/vasilyevstan/LiveTrafficStan/pull/242),
  [#243](https://github.com/vasilyevstan/LiveTrafficStan/pull/243),
  [#244](https://github.com/vasilyevstan/LiveTrafficStan/pull/244),
  [#245](https://github.com/vasilyevstan/LiveTrafficStan/pull/245), and
  [#246](https://github.com/vasilyevstan/LiveTrafficStan/pull/246);
- traffic-recovery release:
  Resume Live, normalized physical vessel sizing, eight exact-IMO reference
  photos, and the separate bounded Starlink layer through
  [#262](https://github.com/vasilyevstan/LiveTrafficStan/pull/262),
  [#263](https://github.com/vasilyevstan/LiveTrafficStan/pull/263),
  [#264](https://github.com/vasilyevstan/LiveTrafficStan/pull/264),
  [#265](https://github.com/vasilyevstan/LiveTrafficStan/pull/265),
  [#266](https://github.com/vasilyevstan/LiveTrafficStan/pull/266), and
  [#267](https://github.com/vasilyevstan/LiveTrafficStan/pull/267);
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
