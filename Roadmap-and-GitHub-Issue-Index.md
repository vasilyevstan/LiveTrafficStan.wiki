# Roadmap and GitHub Issue Index

V1.2 is released. Future work remains in detailed GitHub Issues rather than
being silently expanded.

## Delivered through V1.2

- [#1 Browser geolocation](https://github.com/vasilyevstan/LiveTrafficStan/issues/1):
  one-shot rounded location, Tallinn fallback, dynamic grants, and no
  coordinate persistence.
- [#19 Viewport-driven traffic](https://github.com/vasilyevstan/LiveTrafficStan/issues/19):
  full-canvas footprint, exact polygon display, 100 km eligibility, and
  session-lived provider pauses.
- [#20 Touch marker selection](https://github.com/vasilyevstan/LiveTrafficStan/issues/20):
  exact-first, touch-only 8 CSS-pixel unique-ID fallback.
- [#21 Map initialization containment](https://github.com/vasilyevstan/LiveTrafficStan/issues/21):
  usable controls/status when MapLibre construction fails.
- [#22 Theme-aware traffic artwork](https://github.com/vasilyevstan/LiveTrafficStan/issues/22):
  Light/Dark marker treatment without map/provider recreation.
- [#23 Category silhouettes](https://github.com/vasilyevstan/LiveTrafficStan/issues/23):
  ten provider-reported aircraft/vessel families with generic fallbacks.
- [#25 Slow geolocation acquisition](https://github.com/vasilyevstan/LiveTrafficStan/issues/25):
  20-second bounded lookup, explicit retry, and obsolete-callback rejection.

## Partially delivered foundations

- [#2 Arbitrary centers and searchable locations](https://github.com/vasilyevstan/LiveTrafficStan/issues/2)
  remains open: viewport movement, Home, and location are delivered; named
  search and coordinate entry remain.
- [#4 Aircraft and airline metadata](https://github.com/vasilyevstan/LiveTrafficStan/issues/4)
  remains open: normalized live registration/type/category fields and
  silhouettes exist; licensed metadata enrichment remains.
- [#8 Vessel discovery and context](https://github.com/vasilyevstan/LiveTrafficStan/issues/8)
  remains open: current normalized metadata and silhouettes exist; search,
  filters, metadata-age UX, and ports remain.
- [#9 History and playback](https://github.com/vasilyevstan/LiveTrafficStan/issues/9)
  remains open: bounded in-memory selected-object history exists; persistence,
  configuration, and playback remain.
- [#10 Overlays, themes, and clustering](https://github.com/vasilyevstan/LiveTrafficStan/issues/10)
  remains open: manual Light/Dark is delivered; Auto, clustering, and verified
  observation overlays remain.
- [#11 Hosting and deployment](https://github.com/vasilyevstan/LiveTrafficStan/issues/11)
  remains open: CI is delivered; public hosting, production proxy, deployment,
  and operations remain.
- [#12 PWA, shareable state, preferences, filters, and units](https://github.com/vasilyevstan/LiveTrafficStan/issues/12)
  remains open: validated theme persistence exists; the generalized schema,
  sharing, units, PWA, migration, and reset remain.

## Aircraft and aviation

- [#3 Origin and destination enrichment](https://github.com/vasilyevstan/LiveTrafficStan/issues/3)
- [#4 Aircraft and airline metadata](https://github.com/vasilyevstan/LiveTrafficStan/issues/4)
- [#5 Search, airport overlays, arrivals, departures](https://github.com/vasilyevstan/LiveTrafficStan/issues/5)
- [#6 Alternative aircraft providers](https://github.com/vasilyevstan/LiveTrafficStan/issues/6)

## Marine

- [#7 Global AIS providers and streaming](https://github.com/vasilyevstan/LiveTrafficStan/issues/7)
- [#8 Vessel filters, search, metadata, port overlays](https://github.com/vasilyevstan/LiveTrafficStan/issues/8)

## History, platform, and experience

- [#9 Persistent history, trails, playback](https://github.com/vasilyevstan/LiveTrafficStan/issues/9)
- [#11 Hosting, aircraft proxy, caching, CI](https://github.com/vasilyevstan/LiveTrafficStan/issues/11)

## Roadmap principles

- Deliver the smallest complete compatible slice first.
- Verify provider legality, cost, attribution, and rate limits before coding.
- Prefer existing provider/domain/map boundaries over new frameworks.
- Keep providers independently recoverable.
- Preserve one-shot location privacy, mobile/accessibility, and attribution.
- Create evidence-backed blocker Issues for unavailable authorization,
  licensing, credentials, or platform access instead of inventing data.
- Add infrastructure only for a demonstrated requirement.

The live issue list is authoritative:
<https://github.com/vasilyevstan/LiveTrafficStan/issues>.
