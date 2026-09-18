# Product and V1 Scope

## Product goal

LiveTrafficStan gives a quick, honest view of current air and significant
marine traffic around Tallinn. The primary interaction is the map: users can
change geographic radius and vessel-size threshold, toggle traffic layers, and
select an object for details.

The product favors trustworthy fields and a small operational surface over
speculative enrichment or a broad tracking platform.

## V1 user flow

1. Open the app at the default Tallinn center and 20 km radius.
2. See provider-specific connection state and current visible counts.
3. Toggle aircraft and ship layers independently.
4. Choose a 10, 20, 50, or 100 km radius.
5. Filter vessels to a minimum length of 25, 50, 100, or 150 metres.
6. Select an aircraft or vessel for available identifiers, movement,
   dimensions, timestamps, and source.
7. Watch short movement interpolation and, after observations accumulate, the
   selected object's bounded trail.

## Included in V1

- Fixed configurable center, currently Tallinn.
- Real aircraft and vessel provider integrations.
- Runtime payload validation and application-owned normalized models.
- Metric presentation and honest missing values.
- Provider freshness, expiry, cancellation, reconnect, and partial-failure UX.
- Browser visibility pause/resume.
- Persistent MapLibre GeoJSON sources and original programmatic marker images.
- Responsive controls, keyboard-focus styling, reduced-motion support, and
  visible attribution.
- Deterministic unit tests plus live browser/build verification.
- Comprehensive repository documentation, Wiki, and roadmap issues.

## Explicit non-goals

V1 does not include:

- login, accounts, analytics, or a user database;
- browser geolocation or arbitrary place search;
- remembered settings or shareable state;
- route, origin, destination, airline, airport-board, or port inference;
- persistent history or playback;
- weather/aviation overlays, clustering, themes, or offline mode;
- production cloud hosting, a deployment pipeline, or a general backend.

These are not forgotten tasks. They are specified in
[Roadmap and GitHub Issue Index](Roadmap-and-GitHub-Issue-Index).

## Data-integrity principles

- Never infer a route or destination from heading.
- Never invent unavailable metadata or dimensions.
- Interpolate only between two positions already observed by a provider.
- Keep provider source and update age visible.
- Treat zero traffic as valid when the provider is healthy.
- Let one provider fail without taking down the other provider or map controls.
- Remove expired traffic rather than leaving indefinitely stale markers.

## Completion definition

V1 is complete when the public repository contains the working application,
provider/legal decisions, automated checks, live failure-isolation evidence,
repository documentation, this Wiki, and detailed future issues, with all
changes committed and pushed.
