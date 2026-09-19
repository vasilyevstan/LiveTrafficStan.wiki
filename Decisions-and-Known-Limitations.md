# Decisions and Known Limitations

## Key decisions

### Static-first and application-owned models

No accounts, database, or persistent backend are required. Raw provider fields
stop at adapters; UI/map code consumes normalized application models.

### Provider-safe viewport-driven traffic

Session Home, camera, viewport footprint, and conservative provider query are
distinct. Settled pan, zoom, rotation, pitch, Home, and real resize changes
update the full-canvas footprint. Eligible views use an enclosing-circle query
and exact polygon display filtering. Views requiring more than 100 km, or
unsafe geometry, hide traffic and pause providers rather than presenting
partial coverage.

Aircraft requests remain cadence-capped and session-lived; marine movement
reuses the MQTT connection and five-minute REST gate. Digitraffic's global
incoming stream remains a known bandwidth limitation.

### Privacy-safe one-shot location

Permission is checked without prompting. Granted permission triggers one
rounded lookup, including grants made while the page is open. Coordinates are
session-only and never continuously watched or persisted. Position acquisition
may take up to 20 seconds; timeout keeps the current Home and supports an
explicit retry without accepting obsolete late callbacks.

### Explicit persisted Light and Dark

Light is the default; Dark is manual. Only `light|dark` is stored. Theme changes
reuse MapLibre and deterministically rehydrate custom style state. Traffic uses
theme-aware cyan/amber artwork across ten bounded provider-reported silhouette
families.

### Exact-first touch selection

Mouse remains exact. A completed single-touch tap can use an 8 CSS-pixel box
only after an exact miss and only when one unique currently eligible
application ID remains after world-copy deduplication. Drag, pinch, unknown
input, ambiguity, hidden traffic, and expired traffic are never guessed.

### Local map failure containment

Synchronous MapLibre construction failure is contained around map creation.
The map reports unavailable while controls and provider state remain mounted;
no general recovery framework or automatic retry loop was added.

### Observed motion only

Interpolation ends at observed coordinates. Trails contain observations only.
The app does not predict movement or infer routes.

### Protected `dev` delivery

Feature changes enter checked pull requests to `dev`; releases enter `main`
through checked `dev`-to-`main` pull requests. Force pushes and deletion are
blocked on protected branches.

### Apache-2.0 with preserved attribution

The source license is Apache-2.0 and `NOTICE` preserves original-project and
author credit. Provider-data licenses remain separate.

## Known limitations

- Public provider coverage and availability vary; no provider gives this app
  an SLA.
- Default aircraft access needs a same-origin production proxy.
- Digitraffic is regionally focused and its global MQTT stream is filtered in
  the browser.
- A view needing more than a 100 km enclosing query pauses traffic rather than
  subdividing or clamping the visible area.
- Browser location may be approximate and is never retained after refresh.
- No arbitrary place search or remembered center.
- No route/origin/destination, airline, airport-board, or port inference.
- No persistent history or playback.
- No automatic theme mode, weather/aviation overlays, or clustering.
- No generalized preferences, shareable state, units, PWA, or offline traffic.
- The MapLibre main bundle is intentionally substantial; MQTT is split.
- Canvas traffic is less accessible than a semantic list, although controls,
  status, and details use DOM semantics.

## Change policy

Provider, deployment, map, and enrichment changes must preserve:

- full-canvas viewport truthfulness and provider-safe cadence;
- legal access and visible attribution;
- honest unknown values and timestamps;
- independent provider failures;
- one-shot location privacy;
- persistent MapLibre worker/style lifecycle and local constructor-failure
  containment;
- exact-first input handling and provider-reported category truthfulness;
- bounded resource use and no exposed secrets.

Canonical detail:
[docs/decisions.md](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/decisions.md).
