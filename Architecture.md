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

## Navigation and viewport boundary

The app deliberately separates:

| State | Meaning |
| --- | --- |
| Session Home | Configured Tallinn fallback or rounded one-shot browser location |
| Map camera | Freely pannable, zoomable, rotatable, and pitchable MapLibre view |
| Viewport footprint | Unwrapped polygon sampled from the settled full-canvas perimeter |
| Provider query | Rounded center plus conservative enclosing circle for an eligible footprint |

`TrafficMap` mounts before providers start and reports geometry only after the
map has a usable size. Settled pan, zoom, rotation, pitch, Home, and real resize
changes recalculate the footprint. Floating controls do not reduce it.

Domain code handles longitude wrapping and the antimeridian, rejects invalid or
world-spanning geometry, and permits an enclosing radius no greater than
100 km. Wider or unsafe views hide traffic/trails and pause both providers.
Eligible provider results are filtered again to the actual footprint polygon.
Provider data never fits or moves the camera.

## Aircraft flow

The app requests ADSB.lol through `/api/aircraft`; Vite provides the local
same-origin proxy required because the provider does not currently expose
browser CORS.

One revision-aware scheduler owns all aircraft work:

- requests never overlap;
- starts remain at least 20 seconds apart;
- rapid viewport changes retain only the newest desired enclosing query;
- obsolete in-flight work is aborted and obsolete results are ignored;
- `429` and `Retry-After` produce bounded visible backoff;
- hidden or ineligible views pause without reconstructing the scheduler or
  producing a catch-up burst.

Eligibility is decided at 100 km before ADSB.lol's required integer
nautical-mile conversion. An exact 100 km footprint therefore uses a 54 NM
(100.008 km) transport query while display remains limited to the footprint.

## Marine flow

Digitraffic REST initializes recent locations and metadata. One global
`vessels-v2/#` MQTT connection supplies live locations, metadata, and service
status. Query changes immediately refilter cached records without reconnecting.
Query-triggered REST refreshes are gated to five minutes. Hidden or ineligible
views stop active provider resources while retaining caches and timing gates.
Snapshots reach React at most once per second.

Digitraffic's MQTT subscription is global. Local footprint filtering reduces
rendered traffic but does not reduce incoming stream bandwidth.

## Browser location

The Permissions API is checked without prompting. Already-granted permission,
or a change to granted while the page is open, causes one
`getCurrentPosition` lookup. Coordinates are rounded before application/provider
use, never persisted, never reverse-geocoded, and never continuously watched.
Acquisition is bounded to 20 seconds; timeout keeps the current Home and leaves
an explicit retry available. Request revisions prevent an obsolete late
callback from moving a newer view.

## Map and theme lifecycle

MapLibre owns persistent GeoJSON sources for aircraft, vessels, and the selected
trail. Traffic movement updates source data rather than creating one DOM marker
per object.

Light/Dark changes call `map.setStyle` on the existing map. Because this removes
custom style-owned state, an idempotent installer restores:

- ten marker images;
- three GeoJSON sources;
- five custom layers;
- current data, visibility, and selected trail;
- theme-specific overlay paint.

A style generation prevents obsolete rapid toggles from rehydrating state.
Camera, React selection/history, provider scheduler, and MQTT connection remain.

Synchronous MapLibre construction failure is caught locally. The app shows
**Map unavailable**, does not touch map listeners/resources without an
instance, and keeps controls and provider status mounted.

Provider normalization chooses one of ten application-owned silhouettes:
light/small, generic, heavy, and helicopter for aircraft; cargo, tanker,
passenger, fishing, tug, and generic for vessels. Raw category parsing remains
inside adapters, unknown values use generic shapes, and classification is never
inferred from movement or descriptive fields.

Selection always queries the exact rendered point first. A completed
single-touch tap may use an 8 CSS-pixel box after an exact miss, but only one
unique currently eligible application ID may be selected. World copies
deduplicate by ID; mouse, drag, pinch, ambiguity, hidden, and expired cases do
not receive a guessed selection.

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
