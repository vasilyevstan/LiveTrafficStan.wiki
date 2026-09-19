# Data Providers, Licensing, and Attribution

LiveTrafficStan separates application source licensing from provider and
dataset rights. Apache-2.0 covers application source; runtime and distributed
data retain their own terms and attribution.

## Runtime providers

| Purpose | Source | Boundary and attribution |
| --- | --- | --- |
| Basemap | OpenFreeMap / OpenMapTiles / OpenStreetMap | Direct browser access; MapLibre attribution control remains visible |
| Aircraft | ADSB.lol | ODbL 1.0; fixed same-origin proxy; source attribution in UI |
| Marine | Fintraffic Digitraffic | CC BY 4.0; direct REST and MQTT; source attribution in UI |
| Place search | Photon / OpenStreetMap | Only explicit submitted text; result/source attribution shown |
| Aviation observations | NOAA/NWS Aviation Weather Center | Fixed same-origin route; observation source/time/age shown |

V1.4 retains ADSB.lol after dated comparison with Airplanes.live and OpenSky.
It retains Digitraffic after dated global-AIS evaluation because no authorized
alternative proved a compatible improvement. Digitraffic is regionally focused
and empty output is not presented as a global coverage statement.

## Bundled immutable datasets

### Aircraft metadata

- Source: pinned Mictronics aircraft database release/projection.
- Rights: ODC-By 1.0 database with DbCL 1.0 individual contents.
- Use: lazily loaded ICAO24 shards for registration, manufacturer/model,
  registered operator, and registration-country context.
- Guard: registration conflicts, missing records, reassignment risk, and
  malformed data remain unavailable rather than being guessed.
- Footprint: 6,996,485 raw bytes and 2,605,020 deterministic gzip-9 bytes for
  the generated metadata directory.

### Airports

- Source: pinned OurAirports snapshot.
- Rights: public domain.
- Use: 5,280 large/medium airports for optional map/search/weather context.
- Footprint: 1,329,838 raw bytes and 225,625 deterministic gzip-9 bytes.
- Non-goal: not an operational status, arrivals, departures, or route source.

### Ports

- Source: pinned Natural Earth populated-places projection filtered to
  generalized port context.
- Rights: public domain.
- Use: optional zoom-aware static map context.
- Footprint: 154,218 raw bytes and 22,482 deterministic gzip-9 bytes.
- Non-goal: not port calls, berth status, destination truth, or comprehensive
  port operations.

## Aviation weather

The AWC route requests only current METAR/SPECI data for explicit qualifying
ICAO station IDs. The UI shows observation time, age, station, source, and
attribution. Reports stale after 75 minutes and expire after 120 minutes.

The application does not claim:

- forecast or route weather;
- radar, chart, or global station coverage;
- that an airport without an observation has no weather;
- that a weather station result is an airport operations status.

## Data handling and retention

- Live traffic remains in bounded memory for current display.
- Location is rounded to three decimals and remains session-only.
- Explicit opt-in private history stores only allowlisted normalized ADSB.lol
  and Digitraffic observations with identity, provenance, and source time in
  origin-local IndexedDB.
- The ADSB.lol ODbL and Fintraffic CC BY reviews authorize only personal local
  playback in that browser origin. No export, sharing, synchronization, backend
  history, public retained-history output, or Service Worker live cache is
  covered.
- Durable retention is bounded to 1/6/24 hours, 100,000 records, and 32 MiB
  logical size; the first reached limit prunes oldest receipt-time rows.
- METAR, static metadata/context, destination/ETA enrichment, interpolation
  frames, browser location, and search results are excluded from history.
- No service worker caches live provider, search, tile, or weather responses.
- Static datasets are pinned and regenerated through checked scripts.

## Redistribution and attribution

Distributed derivatives must preserve:

- application Apache-2.0 notices;
- ADSB.lol ODbL attribution;
- Fintraffic CC BY 4.0 attribution;
- OpenStreetMap/OpenMapTiles/OpenFreeMap attribution;
- Photon/OSM search attribution;
- Mictronics/ODC-By/DbCL notices;
- applicable NOAA/NWS/AWC attribution and source identification.

See the repository
[`NOTICE`](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/NOTICE)
and canonical
[provider documentation](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/data-sources-and-licensing.md).

## Explicit authorization blockers

- Selected-flight route data: [#44](https://github.com/vasilyevstan/LiveTrafficStan/issues/44)
- Airport/time-window boards: [#46](https://github.com/vasilyevstan/LiveTrafficStan/issues/46)

No callsign inference, scraping, visible-aircraft-generated board, or client-side
secret is used as a workaround.
