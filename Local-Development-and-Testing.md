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
npm run check:airports
npm run check:ports
npm run build
npm run check:deploy
npm run build:pwa-retire
npm run check:deploy
git diff --check
```

V1.4 release evidence:

- 79 Vitest files passed.
- 376 tests passed.
- Oxlint and strict TypeScript passed.
- Aircraft metadata, airport, and port integrity checks passed.
- Normal and PWA-retirement builds passed.
- Both Wrangler dry runs passed at 13.64 KiB raw / 3.16 KiB gzip.
- Release PR validation:
  [run 35448567985](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/35448567985).
- Exact released-`main` validation:
  [run 35448612145](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/35448612145).
- Exact ancestry-synchronized `dev` validation:
  [run 35448728267](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/35448728267).

## Production preview

```bash
npm run build
npm run preview -- --host 127.0.0.1
```

Use the production preview for browser acceptance so emitted chunks, worker
asset, CSS, and lazy datasets match the release build.

## V1.4 browser acceptance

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
- desktop, 390x844, and 390x568 layouts;
- a real unobscured touch point below the scrollable mobile panel;
- readable attribution and no application diagnostics.

Measured release examples:

- 2,000-vessel fixture: 1,513 visible at default filters.
- Vessel filter updates: 37.6-49.6 ms, no long task.
- Final cluster toggle: 24.6 ms.
- First weather publication: 106 ms.
- Mobile 390x844 panel bottom: 615.5 px; successful drag at y=730.
- Mobile 390x568 panel bottom: 441.4 px; successful drag at y=505.
- V1.4 cold-offline panel height: 489.515625 px at 390x844 and
  329.4375 px at 390x568, both within the 58vh bound.
- V1.4 live smoke: aircraft proxy HTTP 200, one Digitraffic MQTT connection,
  REST 204/200/200, Light/Dark style HTTP 200, one canvas, and no diagnostics.
- V1.4 PWA lifecycle: two tabs reloaded once for both update and rollback;
  retirement preserved exact preferences, history settings, and IndexedDB rows.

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
