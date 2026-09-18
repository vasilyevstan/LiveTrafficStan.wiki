# Troubleshooting and Provider Failure Modes

## Blank map

Inspect style, worker, vector tile, sprite, and glyph requests. MapLibre 6 needs
the explicitly emitted Vite worker:

```text
dist/assets/maplibre-gl-worker-*.js
```

If the worker loads, verify style/tile CORS and WebGL2 support. A successful
style JSON request does not prove that tile parsing completed.

## Aircraft unavailable

The default `/api/aircraft` endpoint needs Vite's proxy. Common causes:

- opening `dist/index.html` directly;
- deploying static files without an equivalent same-origin proxy;
- temporary ADSB.lol rate limiting or outage;
- network filtering;
- an absolute replacement endpoint without browser CORS.

The provider retries on its normal cadence. Zero aircraft is valid when the
provider is healthy; it is different from `Aircraft unavailable`.

## Marine unavailable or reconnecting

Verify HTTPS and WebSocket access to `meri.digitraffic.fi`. VPNs, corporate
proxies, firewalls, and privacy extensions may block MQTT over WebSockets.
Reconnect attempts continue no more often than every 15 seconds, while the app
reports degraded status rather than claiming the stream is current.

## Partial operation

Aircraft and marine state is independent. `PARTIAL` means one remains current
while the other is unavailable. Map errors are also isolated: controls and
traffic provider status remain visible.

## Low traffic counts

- increase radius;
- lower minimum vessel length;
- enable the relevant layer;
- account for receiver coverage and current real-world traffic;
- remember that exact-radius filtering and expiry intentionally remove records.

Vessels with unknown dimensions cannot pass a positive minimum-length filter;
their size is not guessed.

## Selection/trail disappears

The app clears selection when its layer is hidden, filtering removes the
object, or the object expires. Trails contain only observed positions, are
bounded to 15 minutes/180 points, and clear on refresh.

## Startup configuration error

Check `.env.local` for invalid coordinate ranges, malformed URLs, insecure map
or REST protocols, or an insecure marine WebSocket. Restart Vite after edits.

## npm cache error

Use a writable isolated cache rather than changing shared machine permissions:

```bash
npm install --cache /tmp/livetrafficstan-npm-cache
```

## Large bundle warning

MapLibre is the main application renderer and accounts for most of the primary
chunk. MQTT is already split dynamically. The warning does not invalidate a
successful build; investigate substantial regressions rather than adding
unnecessary build machinery.

Canonical detail:
[docs/troubleshooting.md](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/troubleshooting.md).
