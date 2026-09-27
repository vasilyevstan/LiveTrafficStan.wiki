# Release Operations

## Current production

- URL: <https://livetrafficstan.syntal.workers.dev>
- Application source:
  [`3370dfe`](https://github.com/vasilyevstan/LiveTrafficStan/commit/3370dfe3f1cc2614feff894643ed865978ec7edc)
- Exact-main validation:
  [36299844911](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/36299844911)
- Deployment and smoke:
  [36299895010](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/36299895010)
- Cloudflare version: `0cbc0b5d-2e7b-49f0-b649-a2d22ac3a83c`
- Deployed `index.html` SHA-256:
  `79cf1da10b42fccef71d5523f4076612c489912fc4a64967f8bead555e745574`
- Build inputs: `application`, `oci-private-relay`, aircraft photos `true`,
  plausible routes `true`
- Relay release: `1f9a2fd322f141fe761d3bf00113e1ab60526e6c`
- Retained relay rollback release:
  `76540a21291878b44e7f92ceecb37d03a366c0c7`

The public `X-LiveTrafficStan-Release` header returns the exact application
source. Private-relay smoke returned real aircraft JSON. Current rendered
acceptance selected live `BTI877`, made exactly one automatic route request,
rendered TLL to BCN, and made no second route request after an aircraft polling
refresh. A live `FIN7DE` selection rendered HEL to TLL. One MapLibre canvas and
zero horizontal overflow remained at desktop and 390x844.

The relay remains at compatible release
`1f9a2fd322f141fe761d3bf00113e1ab60526e6c`. Its accepted evidence includes a
bounded local `503 Retry-After: 19` recovering to `200`, and a 70-second canary
with 0.2374% combined relay/cloudflared CPU, approximately 65 MB combined
service memory, zero restarts, zero swap, no OOM evidence, and approximately
460 MB available memory.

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
MapLibre canvas, and no external image-provider traffic. Aircraft-photo
acceptance selected the aircraft before hover, made zero selection/sub-dwell
requests, then made exactly one photo request and updated both tooltip and the
already-open details panel with the same exact source.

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
- installs the protected relay bearer value as a Worker secret only for
  `oci-private-relay`;
- binds the exact VPC Service and never falls back to shared egress;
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

Private-relay rollback restores a recorded compatible Worker version or
redeploys an accepted source with `worker-proxy`. The isolated relay may remain
healthy but unused; rollback must not rotate provider identity or expose public
ingress.

Canonical runbook:
[docs/hosting-and-deployment.md](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/hosting-and-deployment.md).
