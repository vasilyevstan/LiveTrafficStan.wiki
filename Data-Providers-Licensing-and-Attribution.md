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

One scheduler polls no faster than every 20 seconds while the page is visible
and the viewport is eligible. Settled viewport and Home changes replace the
latest desired query instead of creating extra requests. Hidden or wide-view
pauses retain cadence and `Retry-After` deadlines. `429` remains explicit and
produces bounded backoff.

The application tests the footprint against its 100 km limit before converting
the conservative enclosing radius to ADSB.lol's integer nautical miles. An
exact 100 km footprint therefore uses 54 NM (100.008 km) transport coverage,
then filters display to the actual viewport polygon.

ADSB.lol's normalized emitter category drives only the bounded aircraft
silhouette mapping:

- A1/A2: light/small fixed-wing;
- A5: heavy fixed-wing;
- A7: helicopter;
- A3/A4/A6, missing, or unsupported: generic fixed-wing.

The mapping follows published DO-260B emitter-category definitions. No model,
speed, altitude, operator, route, or movement inference is used.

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
Digitraffic's subscription remains global, so local viewport filtering does not
reduce incoming MQTT bandwidth.

AIS `shipType` drives only the bounded vessel silhouette mapping:

- 30: fishing;
- 52: tug;
- 60-69: passenger;
- 70-79: cargo;
- 80-89: tanker;
- missing, invalid, or other values: generic vessel.

These boundaries follow ITU-R M.1371. Vessel name, speed, navigation status,
destination, position, and movement do not alter the category.

Official classification references:
[DO-260B emitter categories](https://support.adsbexchange.com/hc/en-us/articles/44705224053517-Emitter-Category-ADS-B-DO-260B-2-2-3-2-5-2)
and [ITU-R M.1371](https://www.itu.int/rec/R-REC-M.1371/en).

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
