# LiveTrafficStan

LiveTrafficStan is a lightweight live map of aircraft and significant vessels
around Tallinn, Estonia. It combines open traffic data with a MapLibre map in a
single responsive React application.

![LiveTrafficStan showing Tallinn-area traffic](https://raw.githubusercontent.com/vasilyevstan/LiveTrafficStan/main/docs/images/live-traffic-map.png)

## What V1 provides

- Live ADSB.lol aircraft refreshed approximately every 20 seconds.
- Live Fintraffic Digitraffic vessels initialized by REST and updated by MQTT.
- OpenFreeMap vector mapping rendered with MapLibre GL JS.
- 10, 20, 50, and 100 km radius controls.
- Independent aircraft/ship layers and minimum ship-length filters.
- Honest details, freshness, provider health, observed-position interpolation,
  and a bounded selected-object trail.
- No accounts, database, analytics, persistent tracking, or API keys.

## Start locally

```bash
git clone https://github.com/vasilyevstan/LiveTrafficStan.git
cd LiveTrafficStan
npm install
npm run dev
```

Open <http://localhost:5173>. The checked-in Tallinn defaults require no
configuration.

## Provider summary

| Purpose | Provider | Data license/access |
| --- | --- | --- |
| Map | OpenFreeMap, OpenMapTiles, OpenStreetMap | Provider/OSM attribution, direct browser access |
| Aircraft | ADSB.lol | ODbL 1.0, local same-origin proxy |
| Marine | Fintraffic Digitraffic | CC BY 4.0, direct REST and MQTT |

The repository is MIT-licensed, but runtime provider data keeps its own license
and attribution requirements.

## Where to go next

- [Product and V1 Scope](Product-and-V1-Scope) explains what V1 does and
  intentionally does not do.
- [Architecture](Architecture) covers provider adapters, lifecycle, MapLibre,
  motion, and deployment boundaries.
- [Data Providers, Licensing, and Attribution](Data-Providers-Licensing-and-Attribution)
  records the provider decisions.
- [Configuration](Configuration) lists all browser-safe overrides and
  operational defaults.
- [Local Development and Testing](Local-Development-and-Testing) provides the
  validation workflow.
- [Roadmap and GitHub Issue Index](Roadmap-and-GitHub-Issue-Index) links every
  detailed deferred-work issue.

Version-controlled repository documents remain the canonical technical source:
[`docs/`](https://github.com/vasilyevstan/LiveTrafficStan/tree/main/docs).
