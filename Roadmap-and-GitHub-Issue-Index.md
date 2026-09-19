# Roadmap and GitHub Issue Index

V1.4.1 is released. Remaining work stays in detailed GitHub Issues and explicit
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

## Separate follow-up

- [#68 Registration/allocation country](https://github.com/vasilyevstan/LiveTrafficStan/issues/68)
  remains a separate enhancement and did not expand stabilization scope.

## Partially delivered and explicitly blocked

- [#11 Hosting and deployment](https://github.com/vasilyevstan/LiveTrafficStan/issues/11):
  CI, deploy-ready Cloudflare Worker/static assets, strict proxying, cache
  rules, smoke, operations, and rollback guidance are delivered. Public
  deployment remains blocked by
  [#39](https://github.com/vasilyevstan/LiveTrafficStan/issues/39).
- [#3 Route enrichment](https://github.com/vasilyevstan/LiveTrafficStan/issues/3):
  official-source evaluation is delivered; authorized date-specific data
  remains blocked by
  [#44](https://github.com/vasilyevstan/LiveTrafficStan/issues/44).
- [#5 Aircraft search, airports, and boards](https://github.com/vasilyevstan/LiveTrafficStan/issues/5):
  local aircraft search and OurAirports context are delivered; operational
  boards remain blocked by
  [#46](https://github.com/vasilyevstan/LiveTrafficStan/issues/46).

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
