# Architecture

LiveTrafficStan is a static-first browser application. React owns application
state and semantic controls, provider adapters own external protocols, and one
MapLibre instance owns geographic rendering.

```text
ADSB.lol -> same-origin proxy -> aircraft scheduler --\
                                                        -> normalized traffic
Digitraffic REST + MQTT -> marine provider ------------/
                                                        -> freshness / filters
                                                        -> history / interpolation
                                                        -> MapLibre + React UI
```

## Main boundaries

| Area | Responsibility |
| --- | --- |
| `src/config` | Typed defaults and Vite environment validation |
| `src/domain` | Normalized models, center helpers, geography, metric formatting |
| `src/providers` | External requests/streams, guards, timestamps, normalization |
| `src/app` | React lifecycle, provider scheduler, location, theme, history |
| `src/traffic` | Filtering, freshness, expiry, trails, interpolation |
| `src/map` | Persistent MapLibre map, style rehydration, sources, layers, icons |
| `src/components` | Status, controls, and detail cards |

## Navigation state boundary

The app deliberately separates:

| State | Meaning |
| --- | --- |
| Session home | Configured Tallinn fallback or rounded one-shot browser location |
| Query center | Center currently used for provider/radius filtering |
| Map camera | Freely pannable and zoomable MapLibre view |
| Radius | Explicit 10/20/50/100 km provider boundary |

Settled user pans update the query center. Pure zoom changes only the camera.
Programmatic startup, Center, radius, location, resize, and style movements do
not feed back as user pans.

## Aircraft flow

The app requests ADSB.lol through `/api/aircraft`; Vite provides the local
same-origin proxy required because the provider does not currently expose
browser CORS.

One revision-aware scheduler owns all aircraft work:

- requests never overlap;
- starts remain at least 20 seconds apart;
- rapid query changes retain only the newest desired center/radius;
- obsolete in-flight work is aborted and obsolete results are ignored;
- `429` and `Retry-After` produce bounded visible backoff;
- hidden tabs pause without a catch-up burst.

## Marine flow

Digitraffic REST initializes recent locations and metadata. One global
`vessels-v2/#` MQTT connection supplies live locations, metadata, and service
status. Query changes immediately refilter cached records without reconnecting.
Query-triggered REST refreshes are gated to five minutes. Snapshots reach React
at most once per second.

## Browser location

The Permissions API is checked without prompting. Already-granted permission,
or a change to granted while the page is open, causes one
`getCurrentPosition` lookup. Coordinates are rounded before application/provider
use, never persisted, never reverse-geocoded, and never continuously watched.

## Map and theme lifecycle

MapLibre owns persistent GeoJSON sources for aircraft, vessels, radius, and the
selected trail. Traffic movement updates source data rather than creating one
DOM marker per object.

Light/Dark changes call `map.setStyle` on the existing map. Because this removes
custom style-owned state, an idempotent installer restores:

- three marker images;
- four GeoJSON sources;
- seven custom layers;
- current data, visibility, radius, and selected trail;
- theme-specific overlay paint.

A style generation prevents obsolete rapid toggles from rehydrating state.
Camera, React selection/history, provider scheduler, and MQTT connection remain.

## Motion and freshness

Interpolation lasts no more than 1.5 seconds and ends at the newest provider
position; there is no extrapolation. Trails contain provider observations only,
last at most 15 minutes, hold at most 180 points per object, and render only for
the selected object.

| Traffic | Stale after | Expires after |
| --- | --- | --- |
| Aircraft | 45 seconds | 120 seconds |
| Marine | 2 minutes | 10 minutes |

## MapLibre/Vite worker and deployment

MapLibre 6 uses an explicitly bundled
`maplibre-gl-worker.mjs?worker&url`; production output must include the hashed
`maplibre-gl-worker-*.js` asset.

The built UI is static except for aircraft CORS. Production needs a narrow
same-origin aircraft proxy or a browser-compatible replacement provider. No
database or general application server is required.

Canonical detail:
[docs/architecture.md](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/architecture.md).
