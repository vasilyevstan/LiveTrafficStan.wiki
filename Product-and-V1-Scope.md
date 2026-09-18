# Product and V1.1 Scope

## Product goal

LiveTrafficStan gives a quick, honest view of current air and significant
marine traffic. The primary interaction is the map: users can move the active
traffic area, keep an explicit radius, return home, change theme, filter
traffic, and select an object for details.

The product favors trustworthy fields, privacy, and a small operational surface
over speculative enrichment or a broad tracking platform.

## V1.1 user flow

1. Open at the configured Tallinn fallback and 20 km radius.
2. If location permission is already granted, or becomes granted while the
   page is open, use one rounded one-shot location as the session home.
3. Otherwise keep Tallinn and expose **Use location** without prompting
   automatically.
4. Pan to move the active traffic query after movement settles.
5. Zoom freely without changing provider scope or the selected radius.
6. Use **Center** to return to the session home and fit the current radius.
7. Select Light or Dark; the explicit choice persists locally.
8. Toggle traffic layers, choose radius and vessel length, and inspect honest
   details and observed trails.

## Included in V1.1

- Real aircraft and vessel integrations with independent failure states.
- Provider-safe pan/radius/location updates.
- Separate session home, active query center, MapLibre camera, and radius.
- Privacy-safe one-shot browser location; no `watchPosition`.
- One persistent MapLibre instance with Light/Dark style rehydration.
- Validated theme storage containing only `light` or `dark`.
- Metric normalized models, honest missing values, freshness, expiry,
  cancellation, reconnect, and partial-failure UX.
- Responsive semantic controls, focus styling, readable attribution, and
  compact short-height mobile layouts.
- Apache-2.0 source licensing with preserved `NOTICE` attribution.
- Protected feature-to-`dev` and `dev`-to-`main` pull-request delivery.

## Explicit non-goals

V1.1 does not include:

- login, accounts, analytics, or a user database;
- continuous location tracking or persisted home/query coordinates;
- arbitrary place search or geocoding;
- route, origin, destination, airline, airport-board, or port inference;
- persistent history or playback;
- automatic/system/solar theme selection;
- weather/aviation overlays or clustering;
- generalized saved preferences, shareable URLs, units, PWA, or offline mode;
- a general application backend.

These remain tracked in
[Roadmap and GitHub Issue Index](Roadmap-and-GitHub-Issue-Index).

## Data-integrity principles

- Never infer a route or destination from heading.
- Never invent unavailable metadata or vessel dimensions.
- Interpolate only between positions already observed by a provider.
- Keep provider source and update age visible.
- Treat zero traffic as valid when the provider is healthy.
- Let one provider fail without disabling the other provider or map controls.
- Remove expired traffic rather than leaving indefinitely stale markers.
- Never turn map movement into unbounded provider requests.

## Released version

V1.1 is published on `main` at
[`8fb39f7`](https://github.com/vasilyevstan/LiveTrafficStan/commit/8fb39f756c670bd2ed9137c3ddeccb96d59963e0)
through release PR [#18](https://github.com/vasilyevstan/LiveTrafficStan/pull/18).
