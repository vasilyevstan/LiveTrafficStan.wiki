# Architecture

## Runtime shape

```text
Browser
  ├─ React application state and semantic panels
  ├─ one persistent MapLibre GL JS map
  ├─ OpenFreeMap style, OpenMapTiles tiles, OpenStreetMap attribution
  ├─ Worker-emitted MapLibre runtime asset
  ├─ ADSB controller → same-origin /api/aircraft
  ├─ Digitraffic REST bootstrap + one direct MQTT stream
  ├─ Photon adapter → explicit named-place requests
  ├─ lazy immutable aircraft/airport/port data
  └─ weather controller → same-origin /api/weather/metar

Vite development middleware or Cloudflare Worker
  ├─ exact validated aircraft route → fixed ADSB.lol upstream
  ├─ exact validated METAR route → fixed AWC upstream
  └─ static assets fallback
```

MapLibre is intentionally not the owner of provider, selection, discovery,
weather, or layer-preference state. React and application-domain modules retain
plain values so style rehydration and optional data failures cannot recreate
providers or lose user state.

## Viewport and traffic pipeline

1. Build an application-owned unwrapped polygon from the four canvas corners.
2. Validate finite dimensions, pitch/rotation projection, and antimeridian
   shape.
3. Round the query center to the existing privacy precision.
4. Compute a conservative enclosing radius.
5. Pause if the application radius exceeds 100 km.
6. Convert the eligible aircraft transport request outward to whole nautical
   miles.
7. Fetch aircraft or reuse the session-lived marine stream/cache.
8. Normalize and freshness-filter provider records.
9. Filter display to the exact polygon.
10. Apply local vessel filters and optional separate clustering.
11. Publish one aircraft and one vessel GeoJSON source.

Camera movement never creates a second scheduler. Aircraft starts remain
non-overlapping and at least 20 seconds apart; MQTT connection attempts remain
15 seconds apart; marine REST/metadata starts remain five minutes apart.
Hidden, offline, ineligible, and unmounted pauses compose while preserving
deadlines.

## Static and optional context

- Aircraft metadata: lazily imported Mictronics ICAO24 shards with
  registration-consistency checks.
- Airports: one pinned reduced OurAirports file with 5,280 large/medium
  airports.
- Ports: one pinned generalized Natural Earth file.
- Weather: airport-derived ICAO station IDs drive bounded AWC requests.

The static map order is ports, airports, weather, then live traffic/trails.
Picking is traffic/cluster first, then weather, airport, and port. Traffic,
weather, airport, and port selection are mutually exclusive.

## Weather lifecycle

The browser accepts only a root-relative same-origin weather endpoint. The
Worker accepts only canonical sorted unique uppercase four-letter ICAO IDs,
maximum 50.

- fixed upstream: `https://aviationweather.gov/api/data/metar`;
- timeout: 8 seconds;
- response cap: 256 KiB;
- redirects and unsafe content types rejected;
- only 200 and 204 accepted;
- empty 200 is an error; JSON `[]` is a valid empty observation set;
- starts remain at least 60 seconds apart and honor longer `Retry-After`;
- reports become stale after 75 minutes and expire after 120 minutes;
- visibility and station-set generation guards reject obsolete callbacks.

There is no startup request and no recurring weather poller.

## Search and location

Coordinate navigation is local. Photon search is typed, cancellable, bounded,
explicit-submit, and cached in memory. One-shot location is rounded before
application use and guarded by navigation revision so late success cannot
override an explicit move.

## Map lifecycle and style rehydration

The application creates one MapLibre instance and uses `setStyle()` for theme
changes. After every style generation it reinstalls:

- theme-keyed traffic images;
- aircraft and vessel sources/layers;
- optional cluster layers;
- ports, airports, and weather;
- trails, visibility, ordering, selection, and interpolation frame.

Generation guards stop stale style callbacks and late async work.

## Deployment boundary

`worker/index.ts` dispatches exact aircraft and weather routes before
Cloudflare Static Assets fallback. Inputs are validated before upstream access;
targets are fixed in source; secrets are not embedded in the browser.

The workflow builds, dry-runs, deploys exact current `main`, and runs production
smoke. Actual public deployment remains blocked by authorized permanent
`CLOUDFLARE_ACCOUNT_ID` and `CLOUDFLARE_API_TOKEN` in
[Issue #39](https://github.com/vasilyevstan/LiveTrafficStan/issues/39).

Canonical detail:
[docs/architecture.md](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/architecture.md).
