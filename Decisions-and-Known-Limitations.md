# Decisions and Known Limitations

## Key decisions

### Static-first and application-owned models

No accounts, database, or persistent backend are required. Raw provider fields
stop at adapters; UI/map code consumes normalized application models.

### Provider-safe movable traffic area

Session home, query center, camera, and radius are distinct. Settled pan updates
the query center, pure zoom is visual, and Center returns home. Aircraft
requests remain cadence-capped; marine movement reuses the MQTT connection.

### Privacy-safe one-shot location

Permission is checked without prompting. Granted permission triggers one
rounded lookup, including grants made while the page is open. Coordinates are
session-only and never continuously watched or persisted.

### Explicit persisted Light and Dark

Light is the default; Dark is manual. Only `light|dark` is stored. Theme changes
reuse MapLibre and deterministically rehydrate custom style state.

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
- Zoom can show map outside the radius, but traffic remains limited to the
  explicit radius.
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

- exact-radius semantics and provider-safe cadence;
- legal access and visible attribution;
- honest unknown values and timestamps;
- independent provider failures;
- one-shot location privacy;
- persistent MapLibre worker/style lifecycle;
- bounded resource use and no exposed secrets.

Canonical detail:
[docs/decisions.md](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/decisions.md).
