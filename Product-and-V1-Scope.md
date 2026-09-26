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
7. Use compact **Operations** for Center, Aircraft, Ships, recovery, discovery,
   contextual layers, provenance, and the traffic legend.
8. Use compact **Location & Settings** for the single location field,
   Auto/Light/Dark, Trails, browser location, history, preferences, sharing,
   reset, and application state. Opening either **More** closes the other
   without losing typed search state.
9. Search current aircraft or vessels locally, apply vessel filters, and inspect
   live details and observed trails. Selection keeps the same eligible marker
   rendered and leaves the camera unchanged through live source updates.
10. On a fine pointer, hover for a short summary. Aircraft show
    callsign/type/registration and, after a 500 ms dwell, may load one direct
    exact-ICAO24 Planespotters photo; vessels show name/flag/AIS destination.
11. Read request-free country allocation in selected details and vessel speed
    in km/h and knots. When a selected live vessel has one of the five reviewed
    exact IMOs, inspect its bundled historical reference photo and visible
    source/license/change caveat.
12. For an eligible selected aircraft, explicitly choose **Find plausible
    route** directly below its heading to request one callsign-based
    ADSB.lol/VRS standing-data route. Treat a plausible result as context,
    never as a filed plan, schedule, date-specific departure/arrival,
    diversion, or operational status. If the provider fails, wait until the
    displayed cooldown ends; the app does not retry automatically.
13. Optionally enable ports, airports, separate AIR/SEA clusters, or METAR/SPECI
   observations.
14. Optionally enable private local history, enter a frozen historical range,
    scrub or play it at 0.5×/1×/2×/4×, and return to live in one action.
15. Choose Metric or aviation/nautical presentation and save allowlisted
    preferences without saving Home, search text, selection, or history.
16. Explicitly create a rounded share fragment for the current camera and
    supported controls. Opening a link does not save it.
17. Install the application shell. Offline startup never labels retained data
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
  bounded aircraft-photo dwell may add an enrichment request.
- Bundled offline ICAO24/MMSI country allocation in selected details.
- Vessel speed in both km/h and knots.
- Exact reported `Sailing vessel` and `Pleasure craft` yacht treatment with
  distinct silhouettes and moving/fresh/length eligibility; Digitraffic's
  Class A-only source still excludes many smaller Class B yachts.
- Property-safe incremental MapLibre source updates that preserve selected
  markers, halos, identity, details, trails, and exact camera state.
- Operations and Location & Settings panels with native mutually exclusive
  disclosures, bounded mobile obstruction, urgent-action promotion, and
  deterministic focus return.
- Local aircraft and vessel discovery; typed vessel filters.
- Selected-aircraft static metadata with identity conflict protection.
- Optional pinned airport and generalized port context.
- Optional separate AIR/SEA clustering.
- Optional bounded AWC METAR/SPECI observations.
- Strict same-origin aircraft and weather Worker routes plus static asset cache
  rules and exact-SHA deployment workflow.
- A default-enabled, explicit-action plausible-route path using direct
  credential-free ADSB.lol/VRS standing data, exact normalized callsign
  identity, local great-circle plausibility, a 32 KiB response cap, and a
  bounded successful-route current-tab cache. The prominent selected-details
  action and cached result respect provider `Retry-After` or a bounded local
  fallback cooldown.
- Production-enabled direct Planespotters aircraft photos through selected
  details or a 500 ms fine-pointer dwell, with exact ICAO24 lookup, unchanged
  returned URLs, mandatory credit/source link, and no image-byte persistence or
  proxying.
- Five bundled historical vessel reference photos selected only by valid exact
  AIS IMO, with fixed Commons revisions, file-specific rights, visible
  attribution/change notices, no runtime image provider, and no HISTORY or
  fallback image.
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
- a claim that public providers offer an availability SLA.

Open external prerequisites are explicit:

- [#11 reliable ADSB.lol production access](https://github.com/vasilyevstan/LiveTrafficStan/issues/11)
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
- Keep cluster IDs transient and outside application entity state.
- Preserve exact source, license, attribution, and immutable version decisions
  for every bundled dataset.

## Released version

V1.6.0 is live at <https://livetrafficstan.syntal.workers.dev>.

- deployed application source:
  [`86d8395`](https://github.com/vasilyevstan/LiveTrafficStan/commit/86d8395c61c1348d3de8e11a9d7b36ad4f6271cc);
- application-source validation:
  [36248212097](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/36248212097);
- deployment and smoke:
  [36248272060](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/36248272060);
- Cloudflare version:
  `d527f34f-29f8-446a-9499-bb0135c7d361`;
- rollback/restoration proof:
  [36188474191](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/36188474191) and
  [36188545228](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/36188545228);
- vessel-photo feature and release PRs:
  [#135](https://github.com/vasilyevstan/LiveTrafficStan/pull/135) and
  [#136](https://github.com/vasilyevstan/LiveTrafficStan/pull/136).
