# Roadmap and GitHub Issue Index

V1.1 is released. Future work remains in detailed GitHub Issues rather than
being silently expanded.

## Delivered or partially delivered in V1.1

- [#1 Browser geolocation](https://github.com/vasilyevstan/LiveTrafficStan/issues/1)
  is closed: one-shot rounded location, Tallinn fallback, dynamic grants, and
  no coordinate persistence are delivered.
- [#2 Arbitrary centers and searchable locations](https://github.com/vasilyevstan/LiveTrafficStan/issues/2)
  remains open: pan/query centers and Center are delivered; named-place search,
  coordinate entry, and geocoder selection remain.
- [#10 Overlays, themes, and clustering](https://github.com/vasilyevstan/LiveTrafficStan/issues/10)
  remains open: manual Light/Dark and contrast are delivered; automatic theme,
  weather, aviation overlays, and clustering remain.
- [#12 PWA, shareable state, preferences, filters, and units](https://github.com/vasilyevstan/LiveTrafficStan/issues/12)
  remains open: only validated theme preference persistence is delivered.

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
- Add infrastructure only for a demonstrated requirement.

The live issue list is authoritative:
<https://github.com/vasilyevstan/LiveTrafficStan/issues>.
