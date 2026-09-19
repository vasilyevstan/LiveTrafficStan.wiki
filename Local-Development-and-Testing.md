# Local Development and Testing

## Setup

Use Node.js 20.19 or newer and npm 10 or newer.

```bash
git clone https://github.com/vasilyevstan/LiveTrafficStan.git
cd LiveTrafficStan
npm install
npm run dev
```

Open <http://localhost:5173>.

## Commands

| Command | Purpose |
| --- | --- |
| `npm run dev` | Vite development server and aircraft proxy |
| `npm run lint` | Oxlint |
| `npm run typecheck` | Strict TypeScript checks |
| `npm test -- --run` | Deterministic Vitest suite |
| `npm run test:watch` | Watch-mode tests |
| `npm run build` | Type-check and create `dist/` |
| `npm run preview` | Serve production output with local aircraft proxy |

Full local validation:

```bash
npm run lint
npm run typecheck
npm test -- --run
npm run build
```

The protected `validate` workflow runs the same gate for pull requests and
pushes targeting `dev` or `main`.

## Branch flow

1. Create a focused branch from current `dev`.
2. Open a detailed pull request back to `dev`.
3. Merge only after `validate` succeeds.
4. Publish checked work through a `dev`-to-`main` release pull request.

Protected branches block force pushes/deletion. Normal work does not use the
administrator emergency bypass.

## Automated coverage

The V1.2 suite contains 69 deterministic tests across 18 files covering:

- configuration and endpoint validation;
- ADSB.lol normalization, viewport enclosing-circle transport, and exact
  polygon filtering;
- aircraft revisions, cadence, cancellation, stale-result rejection, and
  rate-limit backoff;
- Digitraffic normalization, cache filtering, pause/resume, REST/metadata
  gating, and MQTT reuse;
- antimeridian, rotation, pitch, invalid geometry, outside-polygon results, and
  the exact 100 km viewport boundary;
- geolocation permission outcomes, slow success, timeout/retry, stale callback,
  rounding, duplicate suppression, and unmount;
- synchronous MapLibre construction failure containment;
- theme storage fallback and browser colors;
- all ten theme-aware silhouette IDs and provider-category boundaries;
- exact-first touch selection, CSS-pixel threshold, ambiguity, drag, pinch,
  high-DPI behavior, and hidden/expired IDs;
- idempotent MapLibre style installation, image replacement, data, paint, and
  visibility;
- freshness/expiry, filtering, history, and interpolation.

## Browser checklist

1. OpenFreeMap labels, vector geometry, worker, sprites, and glyphs render.
2. Providers reach `LIVE` or truthful provider-specific degraded states.
3. Settled pan, zoom, rotation, pitch, Home, and resize update the full-canvas
   traffic footprint without snapping the camera.
4. An eligible view displays exact polygon-filtered traffic while a view above
   100 km hides traffic/trails and shows the zoom/tilt prompt.
5. Rapid viewport changes preserve one aircraft scheduler, one marine provider,
   20-second aircraft spacing, 15-second MQTT spacing, and five-minute marine
   REST/metadata gates.
6. Center restores session Home without reintroducing radius controls.
7. Granted, prompt, denied, changed-to-granted, slow-success, timeout, and retry
   location flows behave without coordinate persistence.
8. Repeated Light/Dark changes preserve one map, camera, data, all ten image
   families, layers, trail, and provider connections.
9. Exact and near touch selection works only for one eligible marker; outside,
   ambiguous, drag, pinch, and mouse cases are not guessed.
10. 390 x 844 and short 390 x 568 layouts remain usable.
11. Light and Dark attribution remains readable.
12. Blocking one provider leaves the other provider and controls usable.
13. Disabling WebGL shows **Map unavailable** with zero canvases and usable
    sibling controls.

Repeat with `npm run build && npm run preview`; confirm the emitted
`maplibre-gl-worker-*.js` asset and rendered vector tiles.

Use local fixtures, fake clocks, fake maps, mocked fetch, and mocked MQTT for
repeated lifecycle checks. A milestone should make one bounded real-provider
smoke rather than turning browser loops into provider load.

Canonical detail:
[docs/development-and-testing.md](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/development-and-testing.md).
