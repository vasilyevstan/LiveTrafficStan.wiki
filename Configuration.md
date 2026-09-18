# Configuration

Checked-in defaults run without keys. Optional browser-safe values can be
placed in `.env.local` after copying `.env.example`.

| Variable | Default |
| --- | --- |
| `VITE_CENTER_LATITUDE` | `59.437` |
| `VITE_CENTER_LONGITUDE` | `24.7536` |
| `VITE_CENTER_LABEL` | `Tallinn, Estonia` |
| `VITE_MAP_STYLE_URL` | `https://tiles.openfreemap.org/styles/positron` |
| `VITE_AIRCRAFT_ENDPOINT` | `/api/aircraft` |
| `VITE_MARINE_REST_ENDPOINT` | `https://meri.digitraffic.fi` |
| `VITE_MARINE_MQTT_ENDPOINT` | `wss://meri.digitraffic.fi:443/mqtt` |

Latitude/longitude ranges and endpoint URLs are validated during startup.
Invalid values fail explicitly. URL trailing slashes are normalized.

All `VITE_*` values become public browser JavaScript. Never put credentials,
tokens, private URLs, or personal information in them.

## Example center override

```dotenv
VITE_CENTER_LATITUDE=59.45
VITE_CENTER_LONGITUDE=24.70
VITE_CENTER_LABEL=Tallinn Bay
```

Restart Vite after changing environment values.

## Operational defaults

| Setting | Value |
| --- | --- |
| Radius presets/default | 10, 20, 50, 100 km / 20 km |
| Vessel-length presets/default | 25, 50, 100, 150 m / 50 m |
| Aircraft poll | 20 seconds |
| Aircraft stale/expiry | 45 seconds / 120 seconds |
| Marine metadata refresh | 5 minutes |
| Marine MQTT connect/reconnect | 10 seconds / 15 seconds |
| Marine REST lookback | 15 minutes |
| Marine UI batch | 1 second |
| Marine stale/expiry | 2 minutes / 10 minutes |
| Trail | 15 minutes, 180 points per object |
| Interpolation cap | 1.5 seconds |

These values live in `src/config/appConfig.ts`. Behavioral changes should
include relevant deterministic tests.

## Endpoint notes

- The default aircraft path depends on Vite's proxy. A production host needs
  the same rule.
- An absolute aircraft endpoint must allow browser CORS.
- Map styles must be MapLibre-compatible and expose tiles, sprites, and glyphs
  to the browser.
- Marine streaming must provide the Digitraffic `vessels-v2` topics over secure
  WebSockets.

Canonical detail:
[docs/configuration.md](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/configuration.md).
