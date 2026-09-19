# Product and V1.2 Scope

## Product goal

LiveTrafficStan gives a quick, honest view of current air and significant
marine traffic. The primary interaction is the map: the settled visible canvas
defines the traffic area, users can return Home, change theme, filter traffic,
and select an object for details.

The product favors trustworthy fields, privacy, and a small operational surface
over speculative enrichment or a broad tracking platform.

## V1.2 user flow

1. Open at the configured Tallinn fallback using a local Home framing.
2. If location permission is already granted, or becomes granted while the
   page is open, use one rounded one-shot location as the session Home.
3. Otherwise keep Tallinn and expose **Use location** without prompting
   automatically.
4. Pan, zoom, rotate, or pitch; after movement settles, the full map canvas
   becomes the active traffic footprint.
5. If the footprint requires more than a 100 km enclosing query, traffic hides
   and provider work pauses until the view becomes eligible again.
6. Use **Center** to return to the session Home.
7. Select Light or Dark; the explicit choice persists locally.
8. Toggle traffic layers, choose a vessel-length threshold, use exact or
   isolated-touch selection, and inspect honest details and observed trails.

## Included in V1.2

- Real aircraft and vessel integrations with independent failure states.
- Provider-safe viewport and location updates.
- Separate session Home, MapLibre camera, viewport footprint, and conservative
  provider query.
- Exact polygon display filtering after an enclosing-circle provider request.
- Explicit wide/unsafe-view pause rather than clamped or partial coverage.
- Privacy-safe one-shot browser location; no `watchPosition`.
- Twenty-second bounded location acquisition with retry and stale-callback
  rejection.
- One persistent MapLibre instance with Light/Dark style rehydration.
- Contained synchronous map-construction failure with the rest of the interface
  left usable.
- Validated theme storage containing only `light` or `dark`.
- Theme-aware ten-family aircraft and vessel silhouettes based only on
  provider-reported categories.
- Exact-first selection and an 8 CSS-pixel touch-only fallback for one unique
  eligible marker.
- Metric normalized models, honest missing values, freshness, expiry,
  cancellation, reconnect, and partial-failure UX.
- Responsive semantic controls, focus styling, readable attribution, and
  compact short-height mobile layouts.
- Apache-2.0 source licensing with preserved `NOTICE` attribution.
- Protected feature-to-`dev` and `dev`-to-`main` pull-request delivery.

## Explicit non-goals

V1.2 does not include:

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
- Never show a provider query circle as if it were the visible map footprint.
- Never infer a silhouette from speed, name, route, operator, or movement.
- Never guess among multiple touch-nearby traffic objects.

## Released version

V1.2 runtime behavior is published at
[`3cf971c`](https://github.com/vasilyevstan/LiveTrafficStan/commit/3cf971c4a94b8004e9cba5cf4f4e7a0b78ba9553)
through release PR [#33](https://github.com/vasilyevstan/LiveTrafficStan/pull/33).
Current validated `main` is
[`d161ef5`](https://github.com/vasilyevstan/LiveTrafficStan/commit/d161ef5a64235e7a9fd761fa2e26cb0ef3ceab3b)
after documentation-only PR
[#35](https://github.com/vasilyevstan/LiveTrafficStan/pull/35).
