# Roadmap and GitHub Issue Index

V1 keeps future work in detailed GitHub Issues rather than expanding the
implementation silently. Each issue records behavior, likely approach,
alternatives, dependencies, licensing/cost concerns, acceptance criteria, open
questions, and references.

## Location

1. [#1 Add browser geolocation with explicit privacy and fallback UX](https://github.com/vasilyevstan/LiveTrafficStan/issues/1)
2. [#2 Support arbitrary centers and searchable locations](https://github.com/vasilyevstan/LiveTrafficStan/issues/2)

## Aircraft and aviation

3. [#3 Add reliable aircraft origin and destination enrichment](https://github.com/vasilyevstan/LiveTrafficStan/issues/3)
4. [#4 Enrich aircraft and airline metadata and marker categories](https://github.com/vasilyevstan/LiveTrafficStan/issues/4)
5. [#5 Add aircraft search, airport overlays, arrivals, and departures](https://github.com/vasilyevstan/LiveTrafficStan/issues/5)
6. [#6 Evaluate alternative aircraft providers and Airplanes.live access](https://github.com/vasilyevstan/LiveTrafficStan/issues/6)

## Marine

7. [#7 Evaluate global AIS providers and improve marine streaming](https://github.com/vasilyevstan/LiveTrafficStan/issues/7)
8. [#8 Add richer vessel filters, search, metadata, and port overlays](https://github.com/vasilyevstan/LiveTrafficStan/issues/8)

## History and playback

9. [#9 Add persistent history, configurable trails, and playback](https://github.com/vasilyevstan/LiveTrafficStan/issues/9)

## Map experience

10. [#10 Add weather and aviation overlays, themes, and clustering](https://github.com/vasilyevstan/LiveTrafficStan/issues/10)
12. [#12 Add PWA support, shareable state, preferences, filters, and units](https://github.com/vasilyevstan/LiveTrafficStan/issues/12)

## Platform

11. [#11 Add inexpensive hosting, aircraft proxy, caching, and CI](https://github.com/vasilyevstan/LiveTrafficStan/issues/11)

## Roadmap principles

- Deliver the smallest complete compatible slice first.
- Verify provider legality, cost, attribution, and rate limits before coding.
- Prefer existing provider/domain/map boundaries over new frameworks.
- Do not infer unavailable route, destination, dimension, or history facts.
- Keep providers independently recoverable.
- Preserve mobile/accessibility behavior and visible attribution.
- Add infrastructure only for a demonstrated browser, credential, scale, or
  persistence requirement.

The live issue list is authoritative:
<https://github.com/vasilyevstan/LiveTrafficStan/issues>.
