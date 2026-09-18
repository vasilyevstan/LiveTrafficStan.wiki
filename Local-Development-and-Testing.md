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

The V1.1 suite contains 41 deterministic tests covering:

- configuration and endpoint validation;
- ADSB.lol normalization and exact-radius filtering;
- aircraft revisions, cadence, cancellation, stale-result rejection, and
  rate-limit backoff;
- Digitraffic normalization, cache filtering, REST gating, and MQTT reuse;
- geolocation permission outcomes, permission changes, rounding, and failures;
- theme storage fallback and browser colors;
- idempotent MapLibre style installation, data, paint, and visibility;
- freshness/expiry, filtering, history, and interpolation.

## Browser checklist

1. OpenFreeMap labels, vector geometry, worker, sprites, and glyphs render.
2. Providers reach `LIVE` or truthful provider-specific degraded states.
3. Pure zoom does not change query scope or provider activity.
4. Settled pan updates the query area without an immediate aircraft request or
   marine reconnect.
5. Center and radius fitting preserve unrelated controls.
6. Granted, prompt, denied, and changed-to-granted location flows behave
   without coordinate persistence.
7. Repeated and rapid Light/Dark changes preserve one map, camera, data,
   layers, radius, trail, and provider connections.
8. 390 x 844 and short 390 x 568 layouts remain usable.
9. Light and Dark attribution remains readable.
10. Blocking one provider leaves the other provider and controls usable.

Repeat with `npm run build && npm run preview`; confirm the emitted
`maplibre-gl-worker-*.js` asset and rendered vector tiles.

Canonical detail:
[docs/development-and-testing.md](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/development-and-testing.md).
