# Data Providers, Licensing, and Attribution

Provider behavior can change. Recheck official terms before deploying or
changing request volume.

## Map: OpenFreeMap

- Style: `https://tiles.openfreemap.org/styles/positron`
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
- Browser access: no CORS headers observed, so V1 uses a same-origin proxy
- Rate limits: dynamic with service load

The app polls one geographic query about every 20 seconds while visible. The
provider warns that keys may be required in the future, so access assumptions
must be rechecked before deployment.

Official links:
[API](https://api.adsb.lol/docs),
[open-data documentation](https://www.adsb.lol/docs/open-data/api/), and
[API source/rate notes](https://github.com/adsblol/api).

### Why not Airplanes.live?

Airplanes.live was evaluated first. Its point endpoint returned `403` asking
the project to contact the provider and did not expose browser CORS headers.
V1 did not wait on a manual external access grant and used the approved
ADSB.lol fallback.

[Airplanes.live API documentation](https://airplanes.live/api-docs/)

### Why not OpenSky?

Anonymous daily credits are too limited for sustained 20-second polling.
Authenticated access introduces protected OAuth credentials and a server-side
component. It remains a roadmap candidate.

## Marine: Fintraffic Digitraffic

- REST: `https://meri.digitraffic.fi`
- MQTT: `wss://meri.digitraffic.fi:443/mqtt`
- Authentication: none
- Data license: CC BY 4.0
- Attribution: `Source: Fintraffic / digitraffic.fi, license CC 4.0 BY`
- Browser access: direct REST CORS and secure MQTT WebSockets

REST supplies initial locations and metadata. MQTT topics provide live updates:

```text
vessels-v2/+/location
vessels-v2/+/metadata
vessels-v2/status
```

Vessel length and width come only from valid AIS reference-point dimensions.
ETA displays month/day and UTC time without inventing a year.

Official links:
[marine traffic](https://www.digitraffic.fi/en/marine-traffic/),
[instructions](https://www.digitraffic.fi/en/support/instructions/), and
[terms](https://www.digitraffic.fi/en/terms-of-service/).

## License separation

The MIT repository license covers application source. It does not relicense
provider data. The map visibly identifies OpenFreeMap/OpenMapTiles/OpenStreetMap,
ADSB.lol/ODbL, and Fintraffic Digitraffic/CC BY 4.0. V1 does not persist or
redistribute a derived traffic database.

Canonical detail:
[docs/data-sources-and-licensing.md](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/data-sources-and-licensing.md).
