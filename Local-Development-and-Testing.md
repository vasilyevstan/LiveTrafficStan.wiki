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

## Automated coverage

Fixtures and deterministic tests cover configuration, ADSB.lol normalization,
metric conversion, exact-radius filtering, Digitraffic REST/MQTT normalization,
AIS dimensions and ETA, vessel filtering, freshness/expiry, trail pruning and
caps, and interpolation/no extrapolation.

Live providers and WebGL need browser verification.

## Browser checklist

1. Base-map vector geometry and labels render.
2. Status reaches `LIVE` or a truthful provider-specific degraded state.
3. Radius, layer, and vessel-length controls update correctly.
4. Aircraft and vessel selection cards show only available values.
5. Hidden layers or expired objects clear invalid selection.
6. Mobile layout has no horizontal overflow.
7. Attribution remains visible.
8. Blocking aircraft leaves marine usable.
9. Blocking marine leaves aircraft usable.
10. Blocking the map style leaves traffic status and controls usable.
11. Restoring a provider recovers without a page reload.

Repeat with `npm run build && npm run preview`. Confirm
`dist/assets/maplibre-gl-worker-*.js` exists and vector tiles render; the style
JSON loading alone is not sufficient.

## Fixture discipline

Tests should contain only the provider fields needed to prove behavior. Avoid
committing large live captures. Recheck official provider documentation and use
small, rate-conscious probes whenever changing a provider adapter.

Canonical detail:
[docs/development-and-testing.md](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/development-and-testing.md).
