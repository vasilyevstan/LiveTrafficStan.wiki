# Decisions and Known Limitations

## Key decisions

### Static-first

No accounts, database, or persistent backend are needed for V1. Only the
aircraft CORS boundary requires server-side behavior in a deployment.

### Application-owned models

Raw provider fields stop at adapters. UI/map code consumes normalized aircraft,
vessel, timestamp, direction, and provider state.

### OpenFreeMap and MapLibre

The Positron style is key-free, muted, and replaceable. MapLibre uses persistent
GeoJSON sources/layers rather than DOM markers. The module worker is explicitly
bundled through Vite.

### ADSB.lol fallback

Airplanes.live required provider contact and lacked CORS. ADSB.lol was the
smallest verified key-free, ODbL fallback, used through a same-origin proxy.

### Digitraffic REST plus MQTT

REST polling alone cannot provide live movement within the recommended
five-minute cadence. REST initializes data; MQTT supplies live updates.

### Observed motion only

Interpolation ends at observed coordinates. Trails contain observations only.
The app does not predict movement or infer routes.

### Bounded browser memory

History is temporary, time-pruned, point-capped, and selected-only. Refreshing
clears it.

## Known limitations

- Traffic coverage and provider availability vary; no public provider gives
  this application an SLA.
- Default aircraft access needs a same-origin production proxy.
- Digitraffic is regionally focused and its global MQTT stream is filtered in
  the browser.
- No route/origin/destination, airline, airport-board, or port relationship is
  inferred.
- No location search, browser geolocation, saved preferences, shareable state,
  persistent history, or playback.
- No weather/aviation overlays, themes, clustering, or PWA/offline mode.
- No cloud deployment or CI pipeline is included in V1.
- The MapLibre-based main bundle is intentionally substantial; MQTT is split.
- Map canvas content is less accessible than semantic lists, although controls,
  status, and details use DOM semantics.

## Change policy

Provider, deployment, and enrichment changes must preserve:

- exact-radius behavior;
- legal access and visible attribution;
- honest unknown values and timestamps;
- independent provider failures;
- bounded resource use;
- no exposed secrets;
- a working MapLibre worker in development and production.

Canonical detail:
[docs/decisions.md](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/decisions.md).
