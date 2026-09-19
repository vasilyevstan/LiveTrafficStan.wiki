# LiveTrafficStan

LiveTrafficStan V1.2 is a lightweight live map of aircraft and significant
vessels. It combines open traffic data with MapLibre in one responsive React
application without accounts, a database, analytics, or persistent location
tracking.

![LiveTrafficStan V1.2 showing Tallinn-area traffic](https://raw.githubusercontent.com/vasilyevstan/LiveTrafficStan/main/docs/images/live-traffic-map.png)

## What V1.2 provides

- Live ADSB.lol aircraft on one provider-safe 20-second scheduler.
- Live Fintraffic Digitraffic vessels initialized by REST and updated through
  one MQTT connection.
- A full-canvas traffic footprint that follows settled pan, zoom, rotation,
  pitch, Home, and real resize changes.
- A truthful 100 km eligibility boundary: wider or unsafe views hide traffic,
  pause provider work, and ask the user to zoom in or reduce tilt.
- Center returns to the session Home without reintroducing a selectable traffic
  radius.
- Privacy-safe one-shot browser location with a 20-second bounded acquisition
  window, explicit retry, rounded coordinates, and no persistence.
- OpenFreeMap Light and Dark styles rendered by one persistent MapLibre
  instance.
- Theme-aware cyan aircraft and amber vessel artwork across ten
  provider-reported silhouette families.
- Exact-first marker selection plus a touch-only 8 CSS-pixel fallback for one
  unambiguous eligible object.
- Independent provider health, freshness/expiry, filters, detail cards,
  interpolation, and selected-object trails.
- A usable control/status interface even when MapLibre cannot initialize.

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

- [Product and V1.2 Scope](Product-and-V1-Scope)
- [Map Navigation, Location, and Themes](Map-Navigation-Location-and-Themes)
- [Architecture](Architecture)
- [Configuration](Configuration)
- [Data Providers, Licensing, and Attribution](Data-Providers-Licensing-and-Attribution)
- [Local Development and Testing](Local-Development-and-Testing)
- [Troubleshooting and Provider Failure Modes](Troubleshooting-and-Provider-Failure-Modes)
- [Roadmap and GitHub Issue Index](Roadmap-and-GitHub-Issue-Index)

V1.2 runtime behavior was released through
[PR #33](https://github.com/vasilyevstan/LiveTrafficStan/pull/33) at
[`3cf971c`](https://github.com/vasilyevstan/LiveTrafficStan/commit/3cf971c4a94b8004e9cba5cf4f4e7a0b78ba9553).
The current validated `main` head is
[`d161ef5`](https://github.com/vasilyevstan/LiveTrafficStan/commit/d161ef5a64235e7a9fd761fa2e26cb0ef3ceab3b)
after a documentation-only screenshot refresh.

Version-controlled repository documents remain the canonical technical source:
[`docs/`](https://github.com/vasilyevstan/LiveTrafficStan/tree/main/docs).
