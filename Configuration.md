# Configuration

Checked-in defaults run without keys. Optional browser-safe values can be
placed in `.env.local` after copying `.env.example`.

| Variable | Default |
| --- | --- |
| `VITE_CENTER_LATITUDE` | `59.437` |
| `VITE_CENTER_LONGITUDE` | `24.7536` |
| `VITE_CENTER_LABEL` | `Tallinn, Estonia` |
| `VITE_MAP_STYLE_URL` | `https://tiles.openfreemap.org/styles/positron` |
| `VITE_MAP_DARK_STYLE_URL` | `https://tiles.openfreemap.org/styles/dark` |
| `VITE_AIRCRAFT_ENDPOINT` | `/api/aircraft` |
| `VITE_MARINE_REST_ENDPOINT` | `https://meri.digitraffic.fi` |
| `VITE_MARINE_MQTT_ENDPOINT` | `wss://meri.digitraffic.fi:443/mqtt` |

Latitude/longitude ranges and endpoint protocols are validated during startup.
Invalid values fail explicitly and URL trailing slashes are normalized.

All `VITE_*` values become public browser JavaScript. Never put credentials,
tokens, private URLs, or personal information in them.

## Center and theme behavior

The configured center is the Tallinn fallback and initial session home. A
rounded browser location can replace the session home, but neither home nor
query coordinates are persisted.

`VITE_MAP_STYLE_URL` configures Light and `VITE_MAP_DARK_STYLE_URL` configures
Dark. Only the explicit `light` or `dark` choice is stored under
`livetrafficstan.theme`; invalid or unavailable storage falls back to Light.

## Operational defaults

| Setting | Value |
| --- | --- |
| Radius presets/default | 10, 20, 50, 100 km / 20 km |
| Vessel-length presets/default | 25, 50, 100, 150 m / 50 m |
| Settled-pan delay | 350 ms |
| Query/location precision | 3 decimal places |
| Location timeout/cache age | 8 seconds / 5 minutes |
| Aircraft poll | 20 seconds |
| Aircraft maximum rate-limit backoff | 5 minutes |
| Aircraft stale/expiry | 45 seconds / 120 seconds |
| Marine metadata refresh | 5 minutes |
| Marine query REST refresh gate | 5 minutes |
| Marine MQTT connect/reconnect | 10 seconds / 15 seconds |
| Marine REST lookback | 15 minutes |
| Marine UI batch | 1 second |
| Marine stale/expiry | 2 minutes / 10 minutes |
| Trail | 15 minutes, 180 points per object |
| Interpolation cap | 1.5 seconds |

These values live in `src/config/appConfig.ts`. Behavioral changes require
focused deterministic tests.

## Endpoint notes

- The default aircraft path depends on Vite's proxy. Production needs the same
  narrow same-origin rule.
- An absolute aircraft endpoint must allow browser CORS.
- Both map styles must allow browser access to styles, tiles, sprites, and
  glyphs.
- Marine streaming must expose Digitraffic `vessels-v2` topics over secure
  WebSockets.

Restart Vite after changing environment values.

Canonical detail:
[docs/configuration.md](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/configuration.md).
