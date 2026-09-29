# Release Operations

## Current production

- URL: <https://livetrafficstan.syntal.workers.dev>
- Application source:
  [`96d67b6d`](https://github.com/vasilyevstan/LiveTrafficStan/commit/96d67b6da3e395be79acff27b47ad6dee34de309)
- Canonical orbital-enrichment deployment:
  [36627748051](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/36627748051)
- Cloudflare version: `3d6c692e-1a29-4fa4-bbee-2ab5545d9d57`
- Client asset: `assets/index-Cl87tlUV.js`
- Deployed `index.html` SHA-256:
  `140921b505e2043ded16a4ebb09c11a30c4a5f7b8f4d4b8f55120c5bb7f9b97d`
- Build inputs: `application`, `oci-private-relay`, aircraft photos `true`,
  plausible routes `true`, orbital catalog `true`
- Orbital KV namespace: `59178d55418247c4bab473b52a5dc07d`
- Orbital Cron: `17 */2 * * *`
- Current bootstrap: schema `1`, 156 records, retrieval
  `2026-09-29T18:52:12.000Z`, digest
  `f6183329084286f4fbb5cdfcea16e827e751569e7d5919d9e8222eadf95f017d`
- Orbital enrichment: manifest `2026-09-29-v1`, two exact-NORAD records,
  two immutable NASA JPEGs, `95,457` total bytes
- Publication recovery: source
  [`7899c992`](https://github.com/vasilyevstan/LiveTrafficStan/commit/7899c99212f01bb56489033fc9cd442178df7ea0)
  deployed in
  [36616140867](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/36616140867)
  with a stable project identity, independent coordinator schema, reviewed
  `v2` coordinator, and the current bootstrap; the first successful KV
  publication remains open in #162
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

Fresh-profile production acceptance found exactly one primary ORBITS toggle,
matching Operations and upper-left summaries, one same-origin catalog request,
zero browser CelesTrak requests, focus-safe **VIEW**, and one MapLibre canvas.
A deterministic 24-object fixture produced all 20 bounded results. Operations
More was the sole scroll owner; touch, wheel, Page Down, and 25 Tab steps
reached the topmost final result at 390x844, 390x568, and a 315x517-class view.
A separate 844 px layout / 517 px visual viewport run kept the stack at
299.859375 px against the 299.86 px budget. Task labels remained unclipped,
attribution remained visible, and no browser diagnostic occurred.

Cache-disabled orbital-enrichment acceptance used real current Hubble, ISS,
and NORAD `733` features. It observed zero image requests before selection,
exactly one uncached same-origin validated fetch for each reviewed JPEG, exact
decoded dimensions, and one identical ISS Blob URL in selected details and
the later tooltip. Hover, theme, re-selection, and the unreviewed rocket-body
fallback made no image request. A forced terminal image failure did not retry.
One MapLibre canvas, source/rights text, and responsive details remained
intact, with zero NASA requests, same-origin failures, runtime exceptions, or
console errors.

The first orbital-enrichment deployment run
[36627068064](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/36627068064)
deployed exact source `96d67b6d` as Cloudflare version
`7b1233c9-3461-440b-ac5f-1d30b02c0525`. Application assets, orbital catalog,
and enrichment bytes were healthy, but post-deploy aircraft smoke exposed the
recurrent private-relay VPC/guest outage through HTTP `502`. A supported OCI
diagnostic reboot moved the instance through `STOPPING` from `20:35:14Z`,
`STARTING` at `20:35:57Z`, and `RUNNING` at `20:36:28Z`; bounded production
probes recovered to real ADSB JSON at `20:38:04Z`. No rollback was needed.
The canonical exact-source rerun above passed full smoke and release recording
without code, credential, route, provider, firewall, cache, or privacy change.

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
- validates the orbital-enrichment manifest, co-located rights notice,
  immutable inventory, image dimensions/bytes/SHA-256, and Static Asset
  headers without contacting NASA;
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

Versioned vessel photos and orbital-enrichment images add no database,
migration, provider credential, or cache namespace to restore. A forward
rights/identity correction uses a new manifest path; immutable published bytes
are not edited in place.

Private-relay rollback restores a recorded compatible Worker version or
redeploys an accepted source with `worker-proxy`. The isolated relay may remain
healthy but unused; rollback must not rotate provider identity or expose public
ingress.

Canonical runbook:
[docs/hosting-and-deployment.md](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/hosting-and-deployment.md).
