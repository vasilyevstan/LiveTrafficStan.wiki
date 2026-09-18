# Architecture

LiveTrafficStan is a static-first browser application. React owns controls and
details, provider adapters own external protocols, and MapLibre owns geographic
rendering.

```text
ADSB.lol -> same-origin proxy -> aircraft adapter --\
                                                     -> normalized traffic
Digitraffic REST + MQTT -> marine adapter ---------/
                                                     -> freshness / filters
                                                     -> history / interpolation
                                                     -> MapLibre + React UI
```

## Main boundaries

| Area | Responsibility |
| --- | --- |
| `src/config` | Typed defaults and Vite environment validation |
| `src/domain` | Normalized models, geography, and metric formatting |
| `src/providers` | External requests/streams, guards, timestamps, and normalization |
| `src/app` | React provider, time, and history lifecycle hooks |
| `src/traffic` | Filtering, freshness, expiry, trails, and interpolation |
| `src/map` | MapLibre map, sources, layers, icons, radius, selection |
| `src/components` | Status, controls, and detail cards |

## Aircraft flow

The app requests ADSB.lol through `/api/aircraft`. Vite rewrites that path to
the provider because ADSB.lol does not currently return browser CORS headers.
The adapter converts kilometres to an integer nautical-mile provider radius,
then applies exact kilometre filtering in the client. Provider imperial units
are converted to metric values at normalization time.

Aircraft polls do not overlap. Obsolete requests are aborted, background tabs
stop polling, and returning to the page triggers an immediate request.

## Marine flow

Digitraffic REST initializes recent radius-filtered locations and current vessel
metadata. Secure MQTT topics then deliver live locations, metadata, and service
status. The provider keeps the latest record per MMSI, filters exact distance,
removes expired records, and emits at most one React snapshot per second.

MQTT is dynamically imported so marine streaming remains a separate production
chunk. A disconnected stream reconnects while reporting a truthful unavailable
state. Radius changes reuse the MQTT connection and restart only the
radius-limited REST location request.

## Map and movement

One MapLibre instance owns persistent GeoJSON sources for aircraft, vessels, the
radius, and the selected trail. Source data and layer visibility change in
place; React does not create one DOM marker per object.

Movement interpolation lasts no more than 1.5 seconds and ends at the newest
provider position. There is no extrapolation. Trails contain provider
observations only, last at most 15 minutes, hold at most 180 points per object,
and render only for the selected object.

## Freshness

| Traffic | Stale after | Expires after |
| --- | --- | --- |
| Aircraft | 45 seconds | 120 seconds |
| Marine | 2 minutes | 10 minutes |

Provider observation time is preferred; receipt time is the fallback.

## MapLibre/Vite worker

MapLibre 6 parses vector tiles in a module worker. Vite prebundling means
MapLibre cannot infer a valid adjacent worker URL. The application explicitly
imports `maplibre-gl-worker.mjs?worker&url` and calls `setWorkerUrl` before map
construction. Production output must include the hashed
`maplibre-gl-worker-*.js` asset.

## Deployment boundary

The built UI is static except for aircraft CORS. Production needs a narrow
same-origin aircraft proxy or a browser-compatible replacement provider. It
does not need a database or general application server for V1.

Canonical detail:
[docs/architecture.md](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/architecture.md).
