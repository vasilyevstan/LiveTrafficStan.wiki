# Release Operations

## Current production

- URL: <https://livetrafficstan.syntal.workers.dev>
- Application source:
  [`86d8395`](https://github.com/vasilyevstan/LiveTrafficStan/commit/86d8395c61c1348d3de8e11a9d7b36ad4f6271cc)
- Exact-main validation:
  [36248212097](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/36248212097)
- Deployment and smoke:
  [36248272060](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/36248272060)
- Cloudflare version: `d527f34f-29f8-446a-9499-bb0135c7d361`
- Deployed `index.html` SHA-256:
  `39f3b11bd4ccbc42fde2238a40c177f069d2aaaf360d73d2e8b3843150aadecd`
- Build inputs: `application`, `worker-proxy`, aircraft photos `true`,
  plausible routes `true`

The public `X-LiveTrafficStan-Release` header returns the exact application
source. Aircraft remains truthfully degraded when ADSB.lol throttles shared
Cloudflare egress; that provider condition does not invalidate static assets,
marine traffic, search, weather, routes, or photos.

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
