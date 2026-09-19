# Troubleshooting and Provider Failure Modes

## Map does not initialize

The application catches synchronous MapLibre construction failure and keeps
the header, controls, and status panels mounted.

Check:

- WebGL/browser support;
- configured style URLs and network access;
- whether the emitted MapLibre worker loads;
- browser diagnostics and content blockers.

Do not create providers, listeners, timers, or style work without a map
instance.

## Traffic disappeared after zooming out, rotation, or pitch

This is often expected. If the full canvas needs more than a 100 km enclosing
query or has unsafe projection geometry, LiveTrafficStan hides traffic/trails,
pauses acquisition, and shows zoom/tilt guidance.

Zoom in or reduce tilt. Do not expect clamped partial coverage.

## Aircraft is waiting or rate-limited

- Settled camera changes update the latest desired query.
- Starts remain at least 20 seconds apart and never overlap.
- `Retry-After` can extend the wait.
- A stale request cannot publish into a newer viewport.

The current cached display may remain visible while the next eligible request
waits.

## Marine data is empty or disconnected

Digitraffic is regionally focused; empty output does not prove worldwide
coverage absence.

Check:

- secure WebSocket connectivity;
- REST bootstrap status;
- whether the view is eligible;
- whether filters exclude unknown values;
- 15-second reconnect and five-minute REST/metadata gates.

Aircraft should remain independently usable.

## Browser location timed out

Permission and acquisition are different. A granted request can still fail to
produce a fix within 20 seconds.

- Keep the current session Home.
- Use explicit Retry, coordinates, or named search.
- Ensure system location services are available.
- Do not expect continuous tracking or stored coordinates.
- Late callbacks cannot override a newer explicit navigation.

## Named-place search failed

Coordinate entry remains local and available.

Check:

- explicit submit was used;
- `VITE_GEOCODER_ENDPOINT` points to the intended Photon endpoint;
- Photon availability/rate response;
- browser network/CORS diagnostics;
- whether the request was canceled by a newer query.

The search text is disclosed to Photon only after submission.

## Aircraft metadata is missing

The live marker remains valid. Metadata may be absent because:

- the relevant shard has not loaded;
- the ICAO24 key is missing;
- registration conflicts with the live record;
- the static record is malformed, ambiguous, or older;
- the optional asset request failed.

Retry or select another aircraft; do not infer operator or type.

## Airport or port context failed

Both are optional static datasets with isolated failure and explicit Retry.
They never affect live traffic. Airports are not boards or operational status;
ports are not port-call truth.

## Clusters are missing or movement looks less smooth

Clustering is default-off and separate for AIR and SEA. It is visible only
through its configured zoom range and needs at least three points. Per-frame
interpolation is intentionally suspended while clustering is enabled.

Click a cluster to expand. Cluster IDs cannot open entity details or trails.

## METAR is waiting, empty, stale, or unavailable

- Weather is default-off and has no recurring poller.
- First enable or station-set changes may wait for the 60-second start gate.
- Longer `Retry-After` is honored.
- Views with zero eligible stations or more than 50 make no request.
- Reports stale after 75 minutes and disappear after 120 minutes.
- Empty HTTP 200, malformed data, unsafe content type, redirects, timeout, and
  unsupported success statuses are errors.
- HTTP 204 or JSON `[]` is a truthful empty response.

Use explicit Refresh/Retry after the displayed gate. Weather failure does not
block traffic, airports, ports, or map interaction.

## Theme does not follow the system

Only Auto follows `prefers-color-scheme`. Explicit Light or Dark intentionally
ignores system changes. Missing/invalid/inaccessible storage resolves to Light.

If a style fails, the failure is isolated; provider state and camera should
remain intact.

## Mobile map cannot be dragged

At supported narrow sizes the control panel should occupy at most 58% of the
viewport height and scroll internally. Drag from a visibly unobscured point
below it. At 390x844 and 390x568 a map strip must remain touchable.

If the panel covers the full map, record viewport size, panel bounds, and the
attempted touch coordinates as a regression.

## Production deployment is unavailable

The repository is deploy-ready but public deployment is not complete until
protected permanent Cloudflare account/token values exist. See
[#39](https://github.com/vasilyevstan/LiveTrafficStan/issues/39).

Do not place Cloudflare credentials in `VITE_*` variables, source, client
assets, screenshots, logs, or Issue comments. Local Vite and production preview
remain supported.

Canonical runbook:
[docs/troubleshooting.md](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/troubleshooting.md).
