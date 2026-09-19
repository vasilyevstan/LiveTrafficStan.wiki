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

V1.4.1 release evidence:

- 79 Vitest files passed.
- 385 tests passed.
- Oxlint and strict TypeScript passed.
- Aircraft metadata, airport, and port integrity checks passed.
- Normal and PWA-retirement builds passed.
- Both Wrangler dry runs passed.
- Release PR validation:
  [run 35466990100](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/35466990100).
- Exact released-`main` validation:
  [run 35467051431](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/35467051431).
- Exact ancestry-synchronized `dev` validation:
  [run 35467097938](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/35467097938).

## Production preview

```bash
npm run build
npm run preview -- --host 127.0.0.1
```

Use the production preview for browser acceptance so emitted chunks, worker
asset, CSS, and lazy datasets match the release build.

## V1.4.1 browser acceptance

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
- compact mutually exclusive Navigate and Explore / Settings disclosures,
  retained search state, active HISTORY/urgent-action promotion, and focus
  return;
- desktop, 390x844, and 390x568 collapsed/expanded layout bounds;
- a real unobscured touch point below the bounded panel stack;
- readable attribution and no application diagnostics.

Measured release examples:

- 2,000-vessel fixture: 1,513 visible at default filters.
- Every measured dense-vessel input-to-paint duration remained below 50 ms
  without a long task.
- Four mouse/touch aircraft/vessel selection cases retained the same marker and
  details with zero provider delta; two pre-selection trail points appeared.
- Collapsed panel heights were 112 px and 75 px; urgent Settings was 106 px.
- At 390x568, a successful touch drag retained 210 px of usable map.
- V1.4.1 live smoke: 3 aircraft, 27 ships, one aircraft response, one
  Digitraffic MQTT connection with 228 frames, Light/Dark style HTTP 200, one
  canvas, and no diagnostics.
- Actual V1.4.0-to-V1.4.1 PWA update, rollback, failed install, and retirement
  passed; retirement preserved exact preferences, history settings, full
  IndexedDB records, and unrelated caches before normal V1.4.1 was restored.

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
