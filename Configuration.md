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

`livetrafficstan.preferences.v1` is a validated versioned JSON record containing
only:

- `auto|light|dark` theme preference;
- metric or aviation/nautical presentation units;
- aircraft, vessel, port, airport, cluster, and weather visibility;
- structured vessel filters without search text;
- selected-trail visibility and 5/15/30/60-minute duration.

The legacy `livetrafficstan.theme` key is safely migrated/mirrored for rollback.
Missing, invalid, inaccessible, unsupported, old-version, or overlong data
falls back to documented defaults.

Explicit sharing uses a maximum 2,048-character URL fragment. Supported camera
coordinates are rounded to three decimals. Opening a link applies it for that
session but does not automatically save it.

`livetrafficstan.history.settings.v1` stores private-history consent and
retention choice separately. Durable observations live in
`livetrafficstan-history` IndexedDB only after explicit opt-in. Clear and
Disable remove rows atomically; no user history is uploaded.

The application does not persist browser Home/location, search text/results,
selected objects, provider state, playback position, METAR, static metadata,
an automatic camera, or the open/closed state of either More disclosure. Typed
search state survives disclosure switching only while the application remains
mounted.

## Installable shell

`npm run build` emits the normal generated Service Worker. The 4 MiB-bounded
shell contains only root/index, hashed build assets, manifest, favicon, and
versioned icons. Live/provider/map/search/weather/context/history responses are
excluded.

`npm run build:pwa-retire` emits the one-time no-registration retirement
artifact. In the protected production workflow select `pwa-retirement` for the
exact current-main SHA before rolling back to a release that no longer
registers a worker. Keep stable `/sw.js` available for dormant registrations.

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
npm run build:pwa-retire
npm run check:deploy
```
