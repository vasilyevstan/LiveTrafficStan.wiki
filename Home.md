# LiveTrafficStan

LiveTrafficStan V1.1 is a lightweight live map of aircraft and significant
vessels. It combines open traffic data with MapLibre in one responsive React
application without accounts, a database, analytics, or persistent location
tracking.

![LiveTrafficStan V1.1 showing Tallinn-area traffic](https://raw.githubusercontent.com/vasilyevstan/LiveTrafficStan/main/docs/images/live-traffic-map.png)

## What V1.1 provides

- Live ADSB.lol aircraft on a provider-safe 20-second scheduler.
- Live Fintraffic Digitraffic vessels initialized by REST and updated by one
  MQTT connection.
- OpenFreeMap Light and Dark vector styles rendered by one MapLibre instance.
- Automatic traffic-area changes after settled pans; zoom remains visual and
  the selected 10/20/50/100 km radius remains the data boundary.
- Center returns to the session home.
- Privacy-safe one-shot browser location with Tallinn fallback, rounded
  coordinates, and no coordinate persistence.
- Persisted explicit Light/Dark preference.
- Independent aircraft/ship layers, vessel-length filters, detail cards,
  provider health, freshness/expiry, interpolation, and selected-object trails.

## Start locally

```bash
git clone https://github.com/vasilyevstan/LiveTrafficStan.git
cd LiveTrafficStan
npm install
npm run dev
```

Open <http://localhost:5173>. The checked-in defaults require no API keys.

## Provider summary

| Purpose | Provider | Data license/access |
| --- | --- | --- |
| Map | OpenFreeMap, OpenMapTiles, OpenStreetMap | Provider/OSM attribution, direct browser access |
| Aircraft | ADSB.lol | ODbL 1.0, same-origin proxy |
| Marine | Fintraffic Digitraffic | CC BY 4.0, direct REST and MQTT |

LiveTrafficStan source is licensed under Apache License 2.0. Distributed
derivatives must preserve applicable [`NOTICE`](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/NOTICE)
attribution. Runtime provider data retains its own licenses and visible
attribution.

## Where to go next

- [Product and V1.1 Scope](Product-and-V1-Scope)
- [Map Navigation, Location, and Themes](Map-Navigation-Location-and-Themes)
- [Architecture](Architecture)
- [Configuration](Configuration)
- [Data Providers, Licensing, and Attribution](Data-Providers-Licensing-and-Attribution)
- [Local Development and Testing](Local-Development-and-Testing)
- [Troubleshooting and Provider Failure Modes](Troubleshooting-and-Provider-Failure-Modes)
- [Roadmap and GitHub Issue Index](Roadmap-and-GitHub-Issue-Index)

Version-controlled repository documents remain the canonical technical source:
[`docs/`](https://github.com/vasilyevstan/LiveTrafficStan/tree/main/docs).
