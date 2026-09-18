# Data Providers, Licensing, and Attribution

Provider behavior can change. Recheck official terms before deploying or
changing request volume.

## Map: OpenFreeMap

- Light style: `https://tiles.openfreemap.org/styles/positron`
- Dark style: `https://tiles.openfreemap.org/styles/dark`
- Authentication: none
- Browser access: direct
- Data: OpenStreetMap-derived OpenMapTiles vector tiles
- Required behavior: preserve attribution supplied by the source
- Service expectation: public service without an application SLA

Official links:
[quick start](https://openfreemap.org/quick_start/) and
[terms](https://openfreemap.org/tos/).

## Aircraft: ADSB.lol

- Query: `/v2/point/{latitude}/{longitude}/{radius}`
- Radius unit: nautical miles
- Authentication: none for the current public API
- Data license: ODbL 1.0
- Browser access: same-origin proxy because browser CORS is not exposed
- Rate limits: dynamic with service load

One scheduler polls no faster than every 20 seconds while visible. Pan, radius,
and location changes replace the latest desired query instead of creating extra
requests. `429` and `Retry-After` produce explicit bounded backoff.

Official links:
[API](https://api.adsb.lol/docs),
[open-data documentation](https://www.adsb.lol/docs/open-data/api/), and
[API source/rate notes](https://github.com/adsblol/api).

## Marine: Fintraffic Digitraffic

- REST: `https://meri.digitraffic.fi`
- MQTT: `wss://meri.digitraffic.fi:443/mqtt`
- Authentication: none
- Data license: CC BY 4.0
- Attribution: `Source: Fintraffic / digitraffic.fi, license CC 4.0 BY`
- Browser access: direct REST CORS and secure MQTT WebSockets

REST supplies initial locations and metadata. One global MQTT connection
supplies live updates. Query changes reuse that connection and refilter cached
records; query-triggered REST initialization is gated to five minutes.

## Source-license separation

LiveTrafficStan source uses
[Apache License 2.0](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/LICENSE).
Distributed derivatives must retain applicable license, copyright, and
[`NOTICE`](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/NOTICE)
attribution to the original project and author.

Apache-2.0 does not relicense map, aircraft, or marine data. Runtime attribution
continues to identify OpenFreeMap/OpenMapTiles/OpenStreetMap, ADSB.lol/ODbL, and
Fintraffic Digitraffic/CC BY 4.0.

Canonical detail:
[docs/data-sources-and-licensing.md](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/data-sources-and-licensing.md).
