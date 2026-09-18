# Troubleshooting and Provider Failure Modes

## Blank map or broken theme switch

Inspect style, worker, vector tile, sprite, and glyph requests. Production must
contain:

```text
dist/assets/maplibre-gl-worker-*.js
```

If a base map appears after a theme change but traffic/radius disappears,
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
- Treat an approximate result as expected: coordinates are rounded and never
  persisted.

The app intentionally never uses continuous `watchPosition`.

## Pan or zoom shows unexpected traffic

The dashed circle is the provider boundary. Zooming out can expose map outside
that radius but intentionally does not request traffic there. Settled pan moves
the query area; aircraft may wait for the next 20-second boundary while marine
traffic refilters immediately.

If movement causes request bursts, verify pure zoom/programmatic fits are
suppressed and marine query changes do not create a new MQTT client.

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

- increase radius;
- lower minimum vessel length;
- enable the relevant layer;
- account for provider coverage and expiry;
- remember that vessels with unknown dimensions cannot pass a positive length
  filter because size is not guessed.

Selection clears when its layer is hidden, filtering removes the object, or it
expires. Trails contain observations only, are bounded to 15 minutes/180
points, and clear on refresh.

## Startup configuration or npm errors

Invalid coordinate ranges, malformed URLs, insecure map/REST protocols, or
insecure marine WebSockets fail startup explicitly.

For shared-machine npm cache errors, use a writable isolated cache:

```bash
npm install --cache /tmp/livetrafficstan-npm-cache
```

Canonical detail:
[docs/troubleshooting.md](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/troubleshooting.md).
