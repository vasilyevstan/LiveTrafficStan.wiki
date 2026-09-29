# Release Operations

## Current production

- URL: <https://livetrafficstan.syntal.workers.dev>
- Application source:
  [`cea3a1f`](https://github.com/vasilyevstan/LiveTrafficStan/commit/cea3a1f553266a0c4d21e90506904aed6f484887)
- Primary ORBITS/status deployment:
  [36589814477](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/36589814477)
- Cloudflare version: `2fe26151-d18e-4994-a147-887014d84af0`
- Client asset: `assets/index-DZMYhfjJ.js`
- Deployed `index.html` SHA-256:
  `3659dd113e455927925249031198690aae082216ae9e348ba45831bcd3f6d566`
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

Fresh-profile orbital acceptance found exactly one primary ORBITS toggle,
matching Operations and upper-left summaries, one same-origin catalog request,
zero browser CelesTrak requests, focus-safe **VIEW**, one MapLibre canvas, and
a measured 16 px brand/control gap at 1024, 900, and 761 CSS pixels. The
desktop evidence visibly showed `LIVE / 4 aircraft / 33 ships shown` plus four
rendered aircraft. Both 390x844 and 390x568 stayed within the 58vh control
budget with no horizontal overflow. Pass counts varied truthfully with
anchored time/view; deterministic tests retain the stable one-pass/COSMOS
branch.

The first same-source deployment run
[36588659055](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/36588659055)
deployed successfully but exposed the recurrent private-relay VPC/guest outage
through a post-deploy `502`. A diagnostic reboot restored the unchanged
private path from `502` through bounded `503 Retry-After` to real `200` JSON.
The canonical exact-source rerun above passed full smoke. A later controlled
relay-service restart and another exact current-production smoke passed, so
[#174](https://github.com/vasilyevstan/LiveTrafficStan/issues/174) is closed.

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
