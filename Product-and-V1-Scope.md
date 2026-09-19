# Product and V1.3 Scope

## Product goal

LiveTrafficStan gives a quick, honest view of current air and significant
marine traffic. The settled visible map defines the traffic area; optional
search, static context, clustering, and weather add information without
becoming new traffic providers or implying unavailable operations.

The product favors trustworthy fields, explicit provenance, privacy, and a
small operational surface over speculative enrichment or a broad tracking
platform.

## V1.3 user flow

1. Open at the configured Tallinn fallback.
2. Optionally use one rounded browser location as session Home.
3. Navigate by decimal coordinates or an explicitly submitted Photon place
   search.
4. Pan, zoom, rotate, or pitch; after movement settles, the full canvas becomes
   the active traffic footprint.
5. If the enclosing query would exceed 100 km, traffic and observations pause
   truthfully until the view becomes eligible.
6. Use **Center** to return to session Home.
7. Choose Auto, Light, or Dark.
8. Search current aircraft or vessels locally, apply vessel filters, and inspect
   live details and observed trails.
9. Optionally enable ports, airports, separate AIR/SEA clusters, or METAR/SPECI
   observations.

## Included in V1.3

- Independent ADSB.lol and Digitraffic live providers.
- Provider-safe full-canvas viewport acquisition and exact polygon filtering.
- Coordinate entry and explicit-submit named-place search.
- One-shot rounded session-only browser location.
- Auto/Light/Dark themes with one MapLibre instance.
- Theme-aware aircraft and vessel silhouettes.
- Local aircraft and vessel discovery; typed vessel filters.
- Selected-aircraft static metadata with identity conflict protection.
- Optional pinned airport and generalized port context.
- Optional separate AIR/SEA clustering.
- Optional bounded AWC METAR/SPECI observations.
- Strict same-origin aircraft and weather Worker routes plus static asset cache
  rules and exact-SHA deployment workflow.
- Honest missing, stale, expired, waiting, paused, unavailable, and coverage
  states.
- Protected feature-to-`dev` and `dev`-to-`main` delivery.

## Explicit non-goals and blockers

V1.3 does not include:

- login, accounts, analytics, or a user database;
- continuous location tracking or persisted Home coordinates;
- selected-flight origin/destination without authorized date-specific data;
- arrivals/departures boards without an authorized airport/time-window source;
- inferred routes, operators, port calls, boards, weather forecasts, or global
  coverage;
- persistent history or playback;
- generalized saved preferences, shareable state, unit selection, PWA, or
  offline live traffic;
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

V1.3 runtime behavior is published at
[`bee6747`](https://github.com/vasilyevstan/LiveTrafficStan/commit/bee67479f54d892adb59e35e10b48d6d5d87cbe3)
through release PR [#51](https://github.com/vasilyevstan/LiveTrafficStan/pull/51).
Current validated `main` is
[`9fb6b67`](https://github.com/vasilyevstan/LiveTrafficStan/commit/9fb6b677afb81451269f7e9809f2f01f3550304a)
after screenshot PR [#53](https://github.com/vasilyevstan/LiveTrafficStan/pull/53).
