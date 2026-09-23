# Local Development and Testing

## Requirements

- Node.js 20.19+; repository CI currently uses Node 24.
- npm 10+.
- A browser with ES modules, WebSocket, and WebGL support.

## Run the application

```bash
git clone https://github.com/vasilyevstan/LiveTrafficStan.git
cd LiveTrafficStan
npm install
npm run dev
```

Open <http://localhost:5173>. Vite supplies fixed local aircraft and METAR proxy
middleware, so no browser-exposed provider credential is required.

## Validation matrix

Run the same core checks used by protected pull requests:

```bash
npm run lint
npm run typecheck
npm test -- --run
npm run check:aircraft-metadata
npm run check:country-allocations
npm run check:airports
npm run check:ports
npm run build
npm run check:deploy
npm run build:pwa-retire
npm run check:deploy
git diff --check
```

V1.5.3 current validation evidence:

- 95 Vitest files passed.
- 545 tests passed.
- Oxlint and strict TypeScript passed.
- Aircraft metadata, country allocation, airport, and port integrity checks
  passed.
- Normal and PWA-retirement builds passed.
- Both Wrangler dry runs passed.
- Exact released-`main` validation:
  [run 35922291298](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/35922291298).
- Exact production deployment and smoke:
  [run 35922373328](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/35922373328).
- Prior-version rollback and current-version restoration:
  [run 35922516989](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/35922516989) and
  [run 35922782775](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/35922782775).
- Documentation-only `main` validation:
  [run 35927124849](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/35927124849).
- Exact ancestry-synchronized `dev` validation:
  [run 35927264565](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/35927264565).

## Production preview

```bash
npm run build
npm run preview -- --host 127.0.0.1
```

Use the production preview for browser acceptance so emitted chunks, worker
asset, CSS, and lazy datasets match the release build.

## V1.5.3 browser acceptance

Check at minimum:

- one MapLibre canvas and emitted MapLibre worker;
- constructor failure containment;
- eligible, empty, wide, pitched, rotated, wrapped/dateline, and resized views;
- aircraft 20-second cadence and independent marine behavior;
- one direct MQTT connection and preserved reconnect/REST/metadata gates;
- coordinate entry with zero Photon request;
- explicit Photon result, cancellation, keyboard/focus, and cache reuse;
- late geolocation unable to override explicit navigation;
- local aircraft/vessel search and vessel filters;
- request-free selected-detail ICAO24/MMSI country allocation and dual vessel
  speed units;
- aircraft/vessel mouse and touch selection through repeated source updates,
  with complete marker properties, stable details/trails, exact camera, and no
  provider delta;
- lazy metadata, airport, and port load/failure/retry isolation;
- Auto, Light, Dark, storage fallback, and system changes;
- separate AIR/SEA clusters, expansion, filtering, selection, and touch rules;
- METAR first-enable, waiting, station-set changes, stale/expiry, retry,
  visibility, and A-to-B-to-A recovery;
- configurable 5/15/30/60-minute selected trails and deterministic pruning;
- explicit private-history consent, reload persistence, quota/corruption,
  Clear/Disable, two-tab invalidation, frozen playback, gaps, scrub, speed, and
  Return to Live;
- clean preference defaults, storage migration, reset isolation, explicit
  share-fragment precision/precedence/privacy, and presentation-only units;
- installability, first-install truthfulness, exact ten-entry shell allowlist,
  cold-offline HISTORY rendering, source-free fallback, same-map recovery,
  two-tab A-to-B-to-A updates, predecessor assets, excluded navigation, failed/
  interrupted install, unrelated caches, and retirement preservation;
- pointer, wheel, double-click, keyboard, and real touch map movement;
- compact mutually exclusive Operations / Location & Settings disclosures,
  retained search state, active HISTORY/urgent-action promotion, and focus
  return;
- four aircraft silhouettes across five altitude colors, distinct vessel
  hulls, stopped-only red dots, neutral selected halos, and no ordinary
  altitude/state circles;
- fine-pointer aircraft/vessel hover summaries, safe provider text, popup
  cleanup, and no traffic/provider scheduler change;
- production-enabled photo acceptance: explicit selected-detail request or
  500 ms aircraft hover dwell, exact unchanged URL/credit/source-link behavior,
  bounded tab cache, race and failure isolation, HISTORY exclusion, exact
  thumbnail-origin allowlisting, and no persisted provider data;
- exact route E2E: selection made zero requests, Find route made one,
  close/reselect reused the current-tab cache, and Refresh route made one
  deliberate fresh request;
- desktop, 390x844, and 390x568 collapsed/expanded layout bounds;
- a real unobscured touch point below the bounded panel stack;
- readable attribution and no application diagnostics.

Measured release examples:

- Exact route acceptance used live `SAS1716` / `45AB53` / `OY-JZS` and returned
  active Kastrup (`CPH`) to Helsinki-vantaa (`HEL`) with no browser
  diagnostics.
- Final live smoke rendered 4 aircraft and 27 ships from one aircraft proxy
  response and one Digitraffic MQTT connection with 282 frames.
- Light and Dark styles returned HTTP 200; theme change added no aircraft
  request or MQTT reconnect.
- Desktop, 390x844, and 390x568 retained one map and no map error.
- Actual released V1.4.1-to-V1.5.0 PWA update, rollback, failed install, and
  retirement passed; retirement preserved exact preferences, history settings,
  full IndexedDB records, and unrelated caches before the normal application was
  restored.
- Fresh restored production acceptance rendered one 1280x900 MapLibre canvas,
  loaded OpenFreeMap and Digitraffic, showed 32 ships with the marine stream
  connected, observed the exact current release header, and reported no page
  exception.
- Exact-origin Planespotters acceptance returned HTTP 200, preserved the source
  page, and rendered the unchanged 200x137 provider thumbnail.

Existing external OpenFreeMap font-range 404 responses may appear; they are not
application diagnostics.

## Provider-test discipline

- Prefer fake clocks, deterministic fixtures, mocked fetch/MQTT, and local
  middleware.
- Use one rate-conscious live provider smoke per milestone.
- Do not repeatedly probe public providers.
- Preserve provider timing and backoff through theme, map, visibility,
  eligibility, filtering, clustering, and optional-layer tests.
- Keep raw provider fixtures at adapter boundaries and normalized fixtures in
  domain/map tests.

## Dataset verification

Generated static data must be reproducible from pinned sources:

```bash
npm run check:aircraft-metadata
npm run check:country-allocations
npm run check:airports
npm run check:ports
```

Do not manually edit generated projections to make a test pass. Update the
pinned source/transform with license, version, hash, size, and attribution
evidence.

## Canonical references

- [docs/development-and-testing.md](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/development-and-testing.md)
- [docs/hosting-and-deployment.md](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/hosting-and-deployment.md)
- [GitHub Actions](https://github.com/vasilyevstan/LiveTrafficStan/actions)
