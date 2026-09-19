# Configuration

LiveTrafficStan runs with checked-in defaults and no provider key.

## Environment variables

| Variable | Default | Purpose |
| --- | --- | --- |
| `VITE_CENTER_LATITUDE` | `59.437` | Fallback session Home latitude |
| `VITE_CENTER_LONGITUDE` | `24.7536` | Fallback session Home longitude |
| `VITE_CENTER_LABEL` | `Tallinn, Estonia` | Fallback session Home label |
| `VITE_MAP_STYLE_URL` | OpenFreeMap Positron | Light style |
| `VITE_MAP_DARK_STYLE_URL` | OpenFreeMap Dark | Dark style |
| `VITE_AIRCRAFT_ENDPOINT` | `/api/aircraft` | Same-origin aircraft proxy |
| `VITE_GEOCODER_ENDPOINT` | `https://photon.komoot.io/api/` | Explicit-submit Photon search |
| `VITE_WEATHER_ENDPOINT` | `/api/weather/metar` | Same-origin METAR proxy |
| `VITE_MARINE_MQTT_ENDPOINT` | Fintraffic secure WebSocket MQTT | Live vessel updates |
| `VITE_MARINE_REST_ENDPOINT` | Fintraffic location API | Vessel bootstrap and fallback |

The weather browser endpoint must be a root-relative same-origin path.
Absolute, protocol-relative, query-bearing, fragment-bearing, or root-only
weather overrides are rejected before station IDs are sent. The aircraft
endpoint accepts HTTPS or a root-relative path; production uses the checked-in
same-origin proxy.

## Checked-in operational defaults

### Viewport

- Settle delay: 350 ms.
- Privacy rounding: three decimals.
- Maximum eligible enclosing radius: 100 km.
- Touch fallback: 8 CSS pixels after exact miss.

### Aircraft

- Minimum request-start spacing: 20 seconds.
- Requests do not overlap.
- `Retry-After` and newer deadlines remain authoritative.

### Marine

- MQTT reconnect start spacing: 15 seconds.
- REST and metadata start gates: 5 minutes.
- One connection and one requested vessel/topic union.

### Optional static context

- Ports: off by default.
- Airports: off by default.
- Assets load only after first enable and then reuse fulfilled in-memory state.

### Clustering

- Off by default.
- AIR and SEA remain separate.
- Radius: 42 CSS px.
- Minimum count: 3.
- Maximum cluster zoom: 10.

### Weather

- Off by default.
- Minimum request-start spacing: 60 seconds.
- Maximum 50 sorted unique station IDs.
- Timeout: 8 seconds.
- Response cap: 256 KiB.
- Stale after 75 minutes; expired after 120 minutes.
- No startup request and no recurring poller.

## Browser storage

`livetrafficstan.theme` stores only `auto`, `light`, or `dark`. Missing,
invalid, inaccessible, or unsupported storage resolves to Light.

V1.3 does not persist:

- browser-derived or manually entered coordinates;
- selected objects or search history;
- traffic or weather observations;
- layer, clustering, filter, or trail preferences.

## Cloudflare deployment

The checked-in workflow expects protected repository/environment values:

- `CLOUDFLARE_ACCOUNT_ID`
- `CLOUDFLARE_API_TOKEN`

These are deployment credentials, not `VITE_*` values. Never place them in
client assets or commit them. Until the permanent authorized values are
available, use local Vite or production preview and do not claim a public
deployment.

## Local commands

```bash
npm install
npm run dev
npm run lint
npm run typecheck
npm test -- --run
npm run check:aircraft-metadata
npm run check:airports
npm run check:ports
npm run build
npm run check:deploy
```
