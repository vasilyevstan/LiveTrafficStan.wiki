# Release Operations

## Current production

- URL: <https://livetrafficstan.syntal.workers.dev>
- Application source:
  [`ddc414e`](https://github.com/vasilyevstan/LiveTrafficStan/commit/ddc414e26dd8dacb5a9d4e1f528ccec44dc0bf4f)
- Compact-controls deployment:
  [36599339842](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/36599339842)
- Cloudflare version: `98147f84-68c6-49c0-84a3-bc7dc1481897`
- Client asset: `assets/index-Bm-WP8Xp.js`
- Deployed `index.html` SHA-256:
  `dc2f367f02764016570915cc3706494c7c0a6dbb0f1891800720a2994ba75e74`
- Build inputs: `application`, `oci-private-relay`, aircraft photos `true`,
  plausible routes `true`, orbital catalog `true`
- Orbital KV namespace: `59178d55418247c4bab473b52a5dc07d`
- Orbital Cron: `17 */2 * * *`
- Activation catalog: schema `1`, 156 records, digest
  `2cbe00a3285c7bdfd80fe07661b6a14b48279d0629e44c026c6306bb20453d5b`
- First eligible Cron observation: the trigger was installed at
  `2026-09-28T21:46:41Z`; public checks from `22:19:30Z` through `22:31:54Z`
  remained on the exact validated bootstrap, so no successful KV publication
  is claimed for that window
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

Fresh-profile compact-control acceptance found exactly one primary ORBITS
toggle, matching Operations and upper-left summaries, one same-origin catalog
request, zero browser CelesTrak requests, focus-safe **VIEW**, and one
MapLibre canvas. A deterministic 24-object fixture produced all 20 bounded
results. Operations More was the sole scroll owner; touch, wheel, Page Down,
and 38 Tab steps reached the final result at both 390x844 and 390x568. The
stacks stayed within exact 58vh bounds, attribution remained visible and
deduplicated, and no browser diagnostic occurred. The compact unavailable
route and aircraft-photo cards retained the required standing-data,
provider/privacy, cache, and rights wording.

The first compact-controls deployment run
[36598727844](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/36598727844)
deployed Cloudflare version `d09b3caf-9d1f-4364-bf58-0e2c70c69cd2` but exposed
the recurrent private-relay VPC/guest outage through post-deploy aircraft
HTTP `502`. A supported OCI diagnostic reboot moved the instance through
`STOPPING`, `STARTING`, and `RUNNING`; bounded probes then recovered to real
`200 application/json`. No rollback was needed because the application,
Worker release, and orbital route were healthy. The canonical exact-source
rerun above passed full smoke and release recording.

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
  every manifest vessel-photo byte/MIME/cache header;
- when orbital is enabled, resolves one exact KV namespace, attaches one named
  SQLite coordinator and Cron, validates the bootstrap, and smokes the fixed
  catalog route without contacting CelesTrak from the browser request.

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

Orbital compatibility proof:

- pre-orbital target rollback, Cron removal, target `404`, and smoke:
  [36488117751](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/36488117751);
- exact-current-main restoration of KV/coordinator/Cron/catalog and smoke:
  [36488245592](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/36488245592).

The pre-orbital rollback rebuilds exact target source/assets with an
unreachable live coordinator export because Cloudflare cannot directly
activate a version that would orphan the provisioned SQLite class. It adds no
orbital binding or Cron and preserves the namespace for restoration.

Versioned vessel photos add no database, migration, provider credential, or
cache namespace to restore. A forward rights/identity correction uses a new
manifest path.

Private-relay rollback restores a recorded compatible Worker version or
redeploys an accepted source with `worker-proxy`. The isolated relay may remain
healthy but unused; rollback must not rotate provider identity or expose public
ingress.

Canonical runbook:
[docs/hosting-and-deployment.md](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/hosting-and-deployment.md).
