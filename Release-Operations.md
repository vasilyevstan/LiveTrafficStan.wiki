# Release Operations

## Current production

- URL: <https://livetrafficstan.syntal.workers.dev>
- Application source:
  [`d56f890`](https://github.com/vasilyevstan/LiveTrafficStan/commit/d56f8900d25bd57338c459487df6b992edab62f4)
- Exact-main validation:
  [36265842006](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/36265842006)
- Deployment and smoke:
  [36266052761](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/36266052761)
- Cloudflare version: `0c84f9de-8a5e-443c-9fc5-b539b7464fec`
- Deployed `index.html` SHA-256:
  `f9999fd6abd43ff1f780796292eaa26a6a9ed0800747d1a33010a26ca880b7c8`
- Build inputs: `application`, `worker-proxy`, aircraft photos `true`,
  plausible routes `true`

The public `X-LiveTrafficStan-Release` header returns the exact application
source. Aircraft remains truthfully degraded when ADSB.lol throttles shared
Cloudflare egress; that provider condition does not invalidate static assets,
marine traffic, search, weather, routes, or photos.

The first deployment attempt,
[36265893317](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/36265893317),
uploaded version `a17be7e0-9340-49eb-8689-e8db4b63565c` but its immediate smoke
reached an edge still serving the predecessor Worker release header. The
correct `d56f890...` header appeared shortly afterward, and the exact-source
canonical rerun above passed without a source change. #134 tracks adding a
bounded retry for this Worker-header propagation race.

Rendered production acceptance also verified the stable exact-IMO tooltip
photo, fixed source/rights context, keyboard-focus preservation, popup
interaction and Escape behavior, stale-marker cleanup, unmatched omission, one
MapLibre canvas, and no external image-provider traffic.

## Release path

1. Branch from exact current `origin/dev`.
2. Merge focused work into persistent `dev` through a protected PR.
3. Require exact merged-`dev` validation.
4. If a prior squash release left tree-equivalent divergent history, merge the
   accepted `main` ancestry into `dev` through a zero-tree-change sync PR.
   Never merge stale equivalent feature history back into `dev`.
5. Open a checked persistent `dev` to `main` release PR with exact SHAs,
   validation, provider/privacy impact, and rollback.
6. Require exact merged-`main` validation.
7. Dispatch the serialized production workflow for that exact current `main`
   SHA and the recorded build flags.
8. Run automated smoke and a real-browser acceptance for changed MapLibre,
   touch, focus, responsive, or selected-detail behavior.
9. Update canonical documentation, synchronize this Wiki, and record evidence
   in the owning Issue.

Persistent `dev` must never be deleted. Temporary merged feature,
documentation, and ancestry-sync branches are deleted explicitly.

## Deployment contract

The protected production workflow:

- accepts only a full current-`main` SHA;
- checks out and re-verifies that exact SHA;
- reruns lint, strict TypeScript, deterministic tests, required integrity
  checks, build, and Wrangler dry run;
- publishes one Worker/Static Assets version under the shared
  `production-deployment` concurrency lock;
- verifies exact index and worker bytes, release headers, static security/cache
  policy, aircraft status semantics, weather, Digitraffic REST/MQTT, PWA, and
  every manifest vessel-photo byte/MIME/cache header.

Cloudflare credentials exist only in the protected `production` environment.
No secret is copied into client assets or documentation.

## Rollback

Rollback requires exact current-main and target-source SHAs, a recorded
Cloudflare version, target artifact and feature flags, ancestor verification,
and the same serialized production lock. The current smoke policy rebuilds the
target and remains compatible with releases that predate the vessel-photo
manifest.

Historical proof:

- rollback to accepted V1.5.3:
  [36188474191](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/36188474191);
- restoration to V1.6.0:
  [36188545228](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/36188545228).

Versioned vessel photos add no database, migration, provider credential, or
cache namespace to restore. A forward rights/identity correction uses a new
manifest path.

Canonical runbook:
[docs/hosting-and-deployment.md](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/hosting-and-deployment.md).
