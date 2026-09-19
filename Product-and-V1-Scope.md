# Product and V1.4.1 Scope

## Product goal

LiveTrafficStan gives a quick, honest view of current air and significant
marine traffic. The settled visible map defines the traffic area; optional
search, static context, clustering, and weather add information without
becoming new traffic providers or implying unavailable operations.

The product favors trustworthy fields, explicit provenance, privacy, and a
small operational surface over speculative enrichment or a broad tracking
platform.

## V1.4.1 user flow

1. Open at the configured Tallinn fallback.
2. Optionally use one rounded browser location as session Home.
3. Navigate by decimal coordinates or an explicitly submitted Photon place
   search.
4. Pan, zoom, rotate, or pitch; after movement settles, the full canvas becomes
   the active traffic footprint.
5. If the enclosing query would exceed 100 km, traffic and observations pause
   truthfully until the view becomes eligible.
6. Use **Center** to return to session Home.
7. Use the compact **Navigate and Explore** panel for search, Center, Aircraft,
   Ships, and secondary live/context controls under **More**.
8. Use the compact **Settings** panel for Auto/Light/Dark, Trails, and secondary
   preference/history controls under **More**. Opening either More closes the
   other without losing typed search state.
9. Search current aircraft or vessels locally, apply vessel filters, and inspect
   live details and observed trails. Selection keeps the same eligible marker
   rendered and leaves the camera unchanged through live source updates.
10. Optionally enable ports, airports, separate AIR/SEA clusters, or METAR/SPECI
   observations.
11. Optionally enable private local history, enter a frozen historical range,
    scrub or play it at 0.5×/1×/2×/4×, and return to live in one action.
12. Choose Metric or aviation/nautical presentation and save allowlisted
    preferences without saving Home, search text, selection, or history.
13. Explicitly create a rounded share fragment for the current camera and
    supported controls. Opening a link does not save it.
14. Install the application shell. Offline startup never labels retained data
    live and never claims that external basemap tiles are cached.

## Included in V1.4.1

- Independent ADSB.lol and Digitraffic live providers.
- Provider-safe full-canvas viewport acquisition and exact polygon filtering.
- Coordinate entry and explicit-submit named-place search.
- One-shot rounded session-only browser location.
- Auto/Light/Dark themes with one MapLibre instance.
- Theme-aware aircraft and vessel silhouettes.
- Property-safe incremental MapLibre source updates that preserve selected
  markers, halos, identity, details, trails, and exact camera state.
- Two compact task-based control panels with native mutually exclusive
  disclosures, bounded mobile obstruction, urgent-action promotion, and
  deterministic focus return.
- Local aircraft and vessel discovery; typed vessel filters.
- Selected-aircraft static metadata with identity conflict protection.
- Optional pinned airport and generalized port context.
- Optional separate AIR/SEA clustering.
- Optional bounded AWC METAR/SPECI observations.
- Strict same-origin aircraft and weather Worker routes plus static asset cache
  rules and exact-SHA deployment workflow.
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

V1.4.1 does not include:

- login, accounts, analytics, or a user database;
- continuous location tracking or persisted Home coordinates;
- selected-flight origin/destination without authorized date-specific data;
- arrivals/departures boards without an authorized airport/time-window source;
- inferred routes, operators, port calls, boards, weather forecasts, or global
  coverage;
- account, cloud, shared, exported, or cross-device history;
- automatic URL sharing, persisted Home, persisted camera, persisted search, or
  persisted selection;
- cached live/provider responses or an offline OpenFreeMap basemap;
- a claim that retained historical observations are live while offline;
- a general application backend or open forward proxy;
- a claimed public deployment before permanent Cloudflare credentials exist.

Open external prerequisites are explicit:

- [#39 Cloudflare production authorization](https://github.com/vasilyevstan/LiveTrafficStan/issues/39)
- [#44 selected-flight route authorization](https://github.com/vasilyevstan/LiveTrafficStan/issues/44)
- [#46 airport-board authorization](https://github.com/vasilyevstan/LiveTrafficStan/issues/46)

## Data-integrity principles

- Never infer a route, operator, destination, port call, board, or weather
  state from movement or empty results.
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

V1.4.1 is published at
[`389a045`](https://github.com/vasilyevstan/LiveTrafficStan/commit/389a0457d1831cbc787e04f8ae85721eb25e5296)
through release PR [#71](https://github.com/vasilyevstan/LiveTrafficStan/pull/71).
The released tree is
`ac97d4eb608c1ba31410651e8983f361e8ae754a`; exact `main` validation run
[35467051431](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/35467051431)
passed.
