# Troubleshooting and Provider Failure Modes

## Blank map or broken theme switch

Inspect style, worker, vector tile, sprite, and glyph requests. Production must
contain:

```text
dist/assets/maplibre-gl-worker-*.js
```

If the interface shows **Map unavailable**, MapLibre failed before an instance
could be created. Reload once and check WebGL2/graphics support. The rest of the
interface remains mounted intentionally, and the app does not automatically
retry an unknown constructor failure.

If a base map appears after a theme change but traffic disappears,
inspect `style.load` rehydration. Duplicate source/layer errors indicate a
non-idempotent installer. Verify both `VITE_MAP_STYLE_URL` and
`VITE_MAP_DARK_STYLE_URL`, then restart Vite after environment changes.

To reset theme preference, remove `livetrafficstan.theme` from site storage.

## Browser location is not used

- Use HTTPS or localhost.
- Enable operating-system and site-specific browser location access.
- Return to the open page after granting access; supported browsers trigger one
  automatic lookup.
- If the browser does not emit a permission-change event, choose
  **Use location** or reload once.
- Permission grants authorization but does not guarantee a timely
  operating-system position. The bounded lookup allows up to 20 seconds.
- If lookup times out, the current Home stays active and **Use location**
  remains available for an explicit retry.
- Treat an approximate result as expected: coordinates are rounded and never
  persisted.

The app intentionally never uses continuous `watchPosition`.

## Pan, zoom, rotation, or pitch shows unexpected traffic

The full settled canvas is the traffic footprint. Providers receive a
conservative enclosing circle, but the app displays only objects inside the
actual viewport polygon. Aircraft may wait for the next 20-second boundary
while marine traffic refilters immediately.

If the enclosing radius exceeds 100 km, or geometry is unsafe, traffic and
trails hide and the interface shows **Zoom in to see live traffic** or
**Zoom in or reduce tilt to see live traffic**. This is a deliberate pause,
not an empty provider response. Zoom in or reduce tilt; provider work resumes
at the next allowed cadence/reconnect/REST boundary.

If movement causes request bursts, verify settled updates are coalesced,
aircraft cadence remains session-lived, and marine changes do not create a new
MQTT client or bypass the five-minute REST gate.

## Aircraft unavailable

The default `/api/aircraft` endpoint needs Vite's proxy. Common causes:

- opening `dist/index.html` directly;
- deploying static files without an equivalent same-origin proxy;
- temporary ADSB.lol rate limiting or outage;
- network filtering;
- an absolute replacement endpoint without browser CORS.

`429` is visible and produces bounded backoff. Zero aircraft is valid when the
provider is healthy; it differs from `Aircraft unavailable`.

## Marine unavailable or reconnecting

Verify HTTPS and WebSocket access to `meri.digitraffic.fi`. VPNs, proxies,
firewalls, and privacy extensions may block MQTT over WebSockets. Reconnect
attempts occur no more often than every 15 seconds. Query movement must reuse
the current connection.

## Partial operation

Aircraft and marine state is independent. `PARTIAL` means one remains current
while the other is unavailable. Map errors are also isolated: controls and
provider status remain visible.

## Low counts or disappearing selection

- pan or zoom within the supported viewport limit;
- lower minimum vessel length;
- enable the relevant layer;
- account for provider coverage and expiry;
- remember that exact polygon filtering excludes objects inside the larger
  enclosing query circle but outside the visible footprint;
- remember that vessels with unknown dimensions cannot pass a positive length
  filter because size is not guessed.

Selection clears when its layer is hidden, filtering removes the object, or it
expires. Trails contain observations only, are bounded to 15 minutes/180
points, and clear on refresh.

For touch, an exact marker hit is always preferred. An isolated near miss can
select within 8 CSS pixels, but multiple eligible IDs are intentionally
ambiguous and produce the normal empty-hit behavior.

## Startup configuration or npm errors

Invalid coordinate ranges, malformed URLs, insecure map/REST protocols, or
insecure marine WebSockets fail startup explicitly.

For shared-machine npm cache errors, use a writable isolated cache:

```bash
npm install --cache /tmp/livetrafficstan-npm-cache
```

Canonical detail:
[docs/troubleshooting.md](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/troubleshooting.md).
