# Roadmap and GitHub Issue Index

V1.6.0 is released and publicly deployed. Remaining work stays in detailed
GitHub Issues and explicit
blockers rather than being silently expanded.

## Delivered through V1.2

- [#19 Viewport-driven traffic](https://github.com/vasilyevstan/LiveTrafficStan/issues/19)
- [#20 Touch marker selection](https://github.com/vasilyevstan/LiveTrafficStan/issues/20)
- [#21 Map initialization containment](https://github.com/vasilyevstan/LiveTrafficStan/issues/21)
- [#22 Theme-aware traffic artwork](https://github.com/vasilyevstan/LiveTrafficStan/issues/22)
- [#23 Category silhouettes](https://github.com/vasilyevstan/LiveTrafficStan/issues/23)
- [#25 Slow geolocation acquisition](https://github.com/vasilyevstan/LiveTrafficStan/issues/25)

## Delivered in V1.3

- [#2 Locations and search](https://github.com/vasilyevstan/LiveTrafficStan/issues/2):
  decimal coordinates, explicit-submit Photon search, cancellation, cache,
  keyboard/focus, and privacy disclosure.
- [#4 Aircraft metadata](https://github.com/vasilyevstan/LiveTrafficStan/issues/4):
  licensed pinned selected-aircraft context with identity conflict protection.
- [#6 Aircraft provider evaluation](https://github.com/vasilyevstan/LiveTrafficStan/issues/6):
  dated decision retaining ADSB.lol.
- [#7 Marine provider evaluation](https://github.com/vasilyevstan/LiveTrafficStan/issues/7):
  dated decision retaining Digitraffic with truthful regional limitations.
- [#8 Vessel discovery and ports](https://github.com/vasilyevstan/LiveTrafficStan/issues/8):
  local search, filters, metadata age, and optional Natural Earth ports.
- [#10 Themes, clustering, and weather](https://github.com/vasilyevstan/LiveTrafficStan/issues/10):
  Auto, separate AIR/SEA clusters, and bounded AWC METAR/SPECI.

## Delivered in V1.4

- [#9 Persistent history, trails, and playback](https://github.com/vasilyevstan/LiveTrafficStan/issues/9):
  configurable selected trails, explicit opt-in bounded origin-local history,
  cross-tab invalidation, and frozen-range playback.
- [#12 PWA, shareable state, preferences, filters, and units](https://github.com/vasilyevstan/LiveTrafficStan/issues/12):
  versioned preferences, explicit rounded share state, camera restoration,
  presentation units, installability, truthful cold-offline behavior, update
  handover, and retirement rollback.

## Delivered in V1.4.1

- [#64 Keep selected aircraft and vessels visible](https://github.com/vasilyevstan/LiveTrafficStan/issues/64):
  corrected incremental MapLibre property diffs and verified stable aircraft/
  vessel selection, details, trails, camera, and provider behavior.
- [#65 Compact progressive-disclosure controls](https://github.com/vasilyevstan/LiveTrafficStan/issues/65):
  split navigation/exploration from settings, bounded the mobile stack,
  preserved search state, and added deterministic focus return.
- [#66 Full V1.1-V1.4 regression acceptance](https://github.com/vasilyevstan/LiveTrafficStan/issues/66):
  exact-candidate deterministic, rendered-browser, history, PWA lifecycle, and
  one bounded live-provider acceptance.

V1.4.1 was promoted through
[release PR #71](https://github.com/vasilyevstan/LiveTrafficStan/pull/71) at
[`389a045`](https://github.com/vasilyevstan/LiveTrafficStan/commit/389a0457d1831cbc787e04f8ae85721eb25e5296).

## Delivered in V1.5.0

- [#68 Registration/allocation country](https://github.com/vasilyevstan/LiveTrafficStan/issues/68):
  bundled request-free ICAO24/MMSI country allocation in selected details.
- [#73 Vessel speed in km/h and knots](https://github.com/vasilyevstan/LiveTrafficStan/issues/73):
  dual presentation without changing normalized metric values or filters.
- [#77 Truthful traffic visual grammar](https://github.com/vasilyevstan/LiveTrafficStan/issues/77):
  bounded aircraft/vessel silhouettes, moving-yacht eligibility, and shared
  one-knot motion semantics.
- [#78 Operations and Location & Settings](https://github.com/vasilyevstan/LiveTrafficStan/issues/78):
  task ownership, accessible mutually exclusive disclosures, retained search
  state, and mobile map access.
- [#82 Compatible app-owned map-label fonts](https://github.com/vasilyevstan/LiveTrafficStan/issues/82):
  style-compatible label stacks without changing provider scheduling.
- [#86 Clear icons, color, and hover summaries](https://github.com/vasilyevstan/LiveTrafficStan/issues/86):
  removed ordinary traffic rings, added altitude-colored aircraft, distinct
  hull/wing shapes, stopped-only red dots, neutral selection, and request-free
  text-safe hover.
- [#3 Selected-flight route foundation](https://github.com/vasilyevstan/LiveTrafficStan/issues/3):
  explicit exact-identity lookup, rolling attempt guard, and current-tab cache;
  that aviationstack design was later removed and superseded by the V1.6.0
  plausible-route scope.
- [#79 Rights-compliant photos](https://github.com/vasilyevstan/LiveTrafficStan/issues/79):
  the direct exact-ICAO24 aircraft-photo foundation was delivered and tested;
  production activation followed in V1.5.3.

V1.5.0 was promoted through
[release PR #89](https://github.com/vasilyevstan/LiveTrafficStan/pull/89) at
[`1b67bdb`](https://github.com/vasilyevstan/LiveTrafficStan/commit/1b67bdb9faaff82ec313a356cc779b4b9e474d2d).

## Delivered in V1.5.2 and V1.5.3

- Aircraft hover/details show reported altitude in the active unit system, and
  vessels show speed in both km/h and knots while preserving truthful
  unreported values.
- [#90 Fine-pointer aircraft photos](https://github.com/vasilyevstan/LiveTrafficStan/issues/90):
  one exact-ICAO24 direct Planespotters lookup after a 500 ms dwell, with race
  protection and no traffic-scheduler changes.
- [#79 Aircraft photo authorization](https://github.com/vasilyevstan/LiveTrafficStan/issues/79):
  official browser policy, exact-origin CORS, exact thumbnail origins, visible
  credit/source link, and no provider persistence were verified; the issue is
  closed.
- [#39 Cloudflare production authorization](https://github.com/vasilyevstan/LiveTrafficStan/issues/39):
  Workers Free production, exact-SHA smoke, browser acceptance, and real
  prior-version rollback/restoration were completed; the issue is closed.
- [#5 Aircraft search and static airport context](https://github.com/vasilyevstan/LiveTrafficStan/issues/5):
  delivered scope is closed; operational boards remain solely in #46.

## Delivered in V1.6.0

- Credential-free selected-aircraft **Plausible route** through direct
  ADSB.lol/VRS standing data: explicit action only, exact normalized callsign,
  local great-circle plausibility, six-hour bounded tab cache, and visible
  non-authoritative wording/attribution.
- Removed the aviationstack key, Worker endpoint, global attempt quota, and
  runtime Durable Object. The remaining deleted-state tombstone only retires
  the obsolete Cloudflare namespace.
- Rendered browser acceptance verified no selection-time route request, one
  explicit request, plausible HEL-to-TRD presentation, disclaimer/attribution,
  and one explicit refresh request.
- [#131 Plausible-route discoverability](https://github.com/vasilyevstan/LiveTrafficStan/issues/131)
  moved the action below the selected-aircraft heading, reset details scrolling
  on selection, clarified plausible labels/caveats, and added bounded
  `Retry-After`/fallback cooldown without automatic retry.
- Cloudflare exact-byte smoke now retries successful-but-stale assets within a
  bounded 60-second propagation window and rebuilds rollback targets with the
  original environment-variable presence.
- [#44 Route production authorization](https://github.com/vasilyevstan/LiveTrafficStan/issues/44)
  is superseded by the narrower callsign-based plausible-route requirement; no
  authoritative schedule or filed-plan claim was made.
- [#114 Exact-identity vessel photos](https://github.com/vasilyevstan/LiveTrafficStan/issues/114)
  delivered five rights-reviewed bundled ferry photos selected only by
  checksum-valid exact AIS IMO, with fixed Commons revisions, visible
  attribution, immutable assets, takedown support, and no runtime image
  provider.
- [#140 Exact-IMO vessel photos in hover](https://github.com/vasilyevstan/LiveTrafficStan/issues/140)
  reused the 500 ms fine-pointer dwell for the same bundled exact-hull image,
  preserved source/rights/history context, added focus-safe popup interaction
  and stale-marker cleanup, and kept unmatched, touch-only, and sub-dwell
  states photo-free.

Current production is <https://livetrafficstan.syntal.workers.dev> at deployed
application source `d56f8900d25bd57338c459487df6b992edab62f4`,
Cloudflare version `0c84f9de-8a5e-443c-9fc5-b539b7464fec`. Validation run
`36265842006` and deployment run `36266052761` passed. Vessel-photo browser
acceptance covers five selected-detail exact matches plus stable-hover
sub-dwell gating, fixed source/rights context, focus/pointer/Escape behavior,
stale-marker cleanup, unmatched omission, no external image-provider requests,
one MapLibre canvas, and responsive desktop/390-pixel layouts. Rollback run
`36188474191` restored accepted V1.5.3, and restoration run `36188545228`
returned production to V1.6.0 with exact smoke. Later
documentation-only repository commits do not change that artifact; the public
release header identifies the running source.

## Partially delivered and explicitly blocked

- [#11 Hosting and deployment](https://github.com/vasilyevstan/LiveTrafficStan/issues/11):
  public hosting, strict proxying, smoke, browser acceptance, and real rollback
  are delivered. It remains open only for reliable ADSB.lol access from shared
  Cloudflare Worker egress.
- [#46 Airport boards](https://github.com/vasilyevstan/LiveTrafficStan/issues/46):
  no provider/account/terms/budget/sample set is authorized.
- [#130 Cloudflare private transport permissions](https://github.com/vasilyevstan/LiveTrafficStan/issues/130):
  the relay is proven, but Tunnel/VPC bootstrap needs the protected token's
  required Connectivity permissions.

## Roadmap principles

- Deliver the smallest complete compatible slice first.
- Verify provider legality, cost, attribution, and rate limits before coding.
- Prefer existing provider/domain/map boundaries over new frameworks.
- Keep optional and live providers independently recoverable.
- Preserve one-shot location privacy, mobile map access, and attribution.
- Create evidence-backed blocker Issues for unavailable authorization,
  licensing, credentials, or platform access instead of inventing data.
- Do not close a parent Issue while a non-delivered criterion lacks a linked
  measurable blocker.

The live issue list is authoritative:
<https://github.com/vasilyevstan/LiveTrafficStan/issues>.
