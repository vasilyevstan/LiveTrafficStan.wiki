# Release Operations

## Current production

- URL: <https://livetrafficstan.syntal.workers.dev>
- Application source:
  [`9e1d8c23`](https://github.com/vasilyevstan/LiveTrafficStan/commit/9e1d8c23f9047d0bf57b12bd4abc7d5fcae90f63)
- Canonical deployment and smoke:
  [36908605830](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/36908605830),
  successful attempt 2
- Cloudflare version:
  `d83f68ae-907e-4b2d-a086-00b4fde00372`
- Build inputs: `application`, `oci-private-relay`, aircraft photos `true`,
  plausible routes `true`, orbital catalog `true`
- Orbital KV namespace: `59178d55418247c4bab473b52a5dc07d`
- Orbital Cron: `17 */2 * * *`
- Schema-2 bootstrap: `curated-2026-09-30-v1`, 462 records
  (`369 PAY`, `91 R/B`, `2 DEB`), 239,460 bytes, canonical digest
  `5cb57fdeaa99dc585dc6c16e1548aa6e5bd05217f23b28c6ae205b96ee70bde6`,
  file SHA-256
  `9716c21b171085c66f48f57396aec745917e7f30211dc48f4f4f94d3687d6159`
- Orbital enrichment: manifest `2026-09-29-v1`, two exact-NORAD records,
  two immutable NASA JPEGs, `95,457` total bytes
- Coordinated delivery:
  [#242](https://github.com/vasilyevstan/LiveTrafficStan/pull/242) vessel
  artwork,
  [#243](https://github.com/vasilyevstan/LiveTrafficStan/pull/243) orbital
  counts/labels,
  [#244](https://github.com/vasilyevstan/LiveTrafficStan/pull/244) Home
  framing,
  [#245](https://github.com/vasilyevstan/LiveTrafficStan/pull/245) ancestry,
  and [#246](https://github.com/vasilyevstan/LiveTrafficStan/pull/246)
  release
- Relay release: `18082a1e78d5bb9b0c2565f1fe82ae675e1cc9a8`
- Retained relay rollback release:
  `1f9a2fd322f141fe761d3bf00113e1ab60526e6c`

The public `X-LiveTrafficStan-Release` header returns the exact application
source. The catalog remains the literal same-origin
`GET /api/orbits/catalog`. Default/predecessor requests receive the newest
valid schema 1. Only the exact fixed vendor `Accept` receives schema 2.
Representation-specific weak ETags and conditional `304`s, `Vary: Accept`,
cross-representation `200`, and absence of the internal envelope are release
requirements.

One successful scheduled refresh uses the already-fetched validated visual
pair to derive the exact schema-1 member before cross-group substitution,
stores it beside public schema 2 in one internal versioned bundle, and performs
one final write to `orbital:catalog:v2:curated-v1`. The retained
`orbital:catalog:v1` value and immutable v1/v2 visual bootstraps remain
read-only. Browsers never contact CelesTrak and cannot initiate scheduled
provider work.

The nine vessel silhouettes remain source-truthful category symbols rather
than exact hull depictions. At 26 CSS px / DPR 1, deterministic morphology
measured maximum pairwise IoU `0.74813`, minimum normalized symmetric
difference `0.25187`, and a 5 CSS px minimum identity feature. The duplicate
Traffic legend remains intentionally absent.

Exact-release Chrome `154.0.8037.59` acceptance passed 27/27 checks:

- zero catalog requests before ORBITS enable, one negotiated same-origin
  request after enable, and zero browser CelesTrak requests;
- 450 safe modeled positions shown as 192 at raw zoom 1.5, 384 at zoom 3, and
  all 450 at zoom 4.5;
- complete 24-page Catalog discovery, exact name/NORAD/designator search,
  exact type/group filters, unavailable NORAD `69123`, and rank-hidden NORAD
  `23802` as a selected exception without camera movement;
- Light-to-Dark style restoration with the complete source, shown-ID filter,
  highlight, selection, one canvas, one orbital worker, and one catalog
  request retained;
- final-row, attribution, wheel, Page Down, Tab, and trusted-touch reachability
  at 390x844 and 390x568 with no horizontal overflow;
- independent aircraft and marine operation and no release-caused runtime,
  console, critical HTTP, or network failure.

The map follow-up production pass then proved all nine maritime-blue vessel
classes at 26/29/36/45 CSS px, DPR 1/2, both themes and all marker states;
`ORBITS · 192 SHOWN · 0 PASSES ≤90M` with exact `HUBBLE` and `ISS` labels;
and exact 30 km initial/Home/Center framing on desktop and 390x568 mobile.
One map canvas persisted, attribution remained visible, one deterministic
`34 NM` request served all framing states, and no runtime/log/HTTP error or
long task over 50 ms occurred.

![Production vessel symbols](https://github.com/user-attachments/assets/68548ff8-3f22-4fa8-931b-edc6106caff4)

![Production orbital mobile summary](https://github.com/user-attachments/assets/4fbe2001-338d-427a-95f8-b1397460dca9)

The smaller-marker release through #251-#253 reduced only the vessel symbol
multiplier from `1.04` to `0.86`. Public Chrome on exact source
`9e1d8c23...` proved all nine unchanged classes at 22/24/30/37 CSS px across
DPR 1/2, Light/Dark, headings, state overlays, desktop, and mobile. Every
fixture marker remained pickable, one map/canvas/source/layer set persisted,
attribution remained visible, and zero fixture-added protected requests or
browser errors occurred.

![Production vessel symbols at the reduced scale](https://github.com/user-attachments/assets/f9157cbf-e325-4d8d-bd45-573ae39db97e)

![Production vessel symbols at 390x568](https://github.com/user-attachments/assets/d16a52c8-9b73-4215-8c5a-d88a3f9bae05)

The unchanged-tree 512-record benchmark measured search p95 `1.9 ms` desktop /
`5.6 ms` at 4x CPU, filter p95 `1.5 / 6.8 ms`, position tick p95 `3.1 ms`,
prediction p95 `478.7 ms`, latest replacement acknowledgement `15.7 ms`, and
zero tasks over 50 ms. A 602.74-second bounded soak retained one canvas, one
active orbital worker, one catalog request, and bounded heap/listener/timer
counts.

Ordinary atomic publication:

- retrieval: `2026-10-01T02:17:32.034Z`;
- schema 2: source `kv`, 462 records
  (`369 PAY`, `91 R/B`, `2 DEB`), digest
  `ef7abc9080efe0ec338b1b0e516c54b27c75cd8dfb4239fa1f944f16fbbeb443`,
  weak ETag
  `W/"ef7abc9080efe0ec338b1b0e516c54b27c75cd8dfb4239fa1f944f16fbbeb443"`;
- same-refresh schema 1: source `kv`, 156 records, digest
  `018ee9ff6c9c161485f37f5a22cfaa5a6fdd2524a4ae7fc49a12947c4478e2e5`,
  weak ETag
  `W/"018ee9ff6c9c161485f37f5a22cfaa5a6fdd2524a4ae7fc49a12947c4478e2e5"`;
- both representations: same retrieval, own conditional `304`, distinct
  ETags, cross-representation conditional `200`, exact visual-population
  match, `Vary: Accept`, and no internal-envelope exposure;
- verifier completion: `2026-10-01T02:25:11.854Z`.

The `00:17` scheduled invocation arrived before the prior gate opened at
`2026-10-01T00:17:35.578Z` and correctly returned `not-due`; the ordinary
`02:17` invocation published the bundle. No manual refresh and no
browser/on-demand provider request was used.

Release rollback/restoration record:

- rollback run / activated version:
  `36807920596` / `2891a8b4-8111-4d7c-be93-1d355ebdf289`;
- restoration run / restored version:
  `36808295755` / `83b98933-a609-405e-b07c-3e4f4ded46e8`.

The current release retains that source/version as its byte-exact rollback
target. Deployment attempt 1 published version
`45cccadf-0456-4812-aed3-54286886a3c0` but failed smoke only on the unchanged
OCI relay `502`. The supported diagnostic reboot produced
`STOPPING -> STARTING -> RUNNING`, bounded probes recovered real aircraft JSON,
and the exact same workflow run passed on attempt 2 as version
`6b6043b8-3a14-49c0-8af3-b5843f8eb09f`; no application rollback or provider
fallback was used.

Physical iOS Safari and Android Chrome were unavailable in the release
environment; Chrome DPR/touch/visual-viewport evidence is not a physical-device
claim. Broader orbital purpose/image expansion remains separately tracked and
must not infer mission, operator, purpose, or imagery.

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
- supplies the protected relay bearer value through a mode-600 temporary
  Wrangler `--secrets-file` in the same exact-source deployment only for
  `oci-private-relay`, then removes that file in an `always()` cleanup;
- binds the exact VPC Service and never falls back to shared egress;
- verifies exact index and worker bytes, release headers, static security/cache
  policy, aircraft status semantics, weather, Digitraffic REST/MQTT, PWA, and
  every manifest vessel-photo byte/MIME/cache header;
- retries only an otherwise valid stale Worker release header within the
  bounded 60-second propagation schedule;
- for `oci-private-relay`, retries only marked local admission for at most
  twelve attempts, 330 seconds of guided sleep, and nine minutes end to end,
  while still requiring eventual real aircraft JSON;
- validates the orbital-enrichment manifest, co-located rights notice,
  immutable inventory, image dimensions/bytes/SHA-256, and Static Asset
  headers without contacting NASA;
- when orbital is enabled, resolves one exact KV namespace, attaches one named
  SQLite coordinator and Cron, validates the immutable schema-2 bootstrap, and
  smokes the literal catalog route without contacting CelesTrak from the
  browser request;
- for the current dual contract, verifies default schema 1, fixed-Accept
  schema 2, `Vary: Accept`, distinct representation ETags/conditional `304`s,
  cross-representation `200`, both target validators, no internal-envelope
  exposure, and current KV schema-1 freshness whenever schema 2 is served from
  KV.

Cloudflare credentials exist only in the protected `production` environment.
No secret is copied into client assets or documentation.

## Rollback

Rollback requires exact current-main and target-source SHAs, a recorded
Cloudflare version, target artifact and feature flags, ancestor verification,
and the same serialized production lock. The current smoke policy rebuilds the
target and remains compatible with releases that predate the vessel-photo
manifest or the current orbital negotiation contract.

Orbital smoke feature-detects target capabilities without statically
dereferencing unavailable exports:

- dual-representation targets run default schema 1 plus negotiated schema 2,
  `Vary: Accept`, distinct ETags/cross-representation behavior, and both
  validators;
- schema-2-only targets such as the pre-negotiation base validate their own
  single default representation and validator;
- schema-1-only targets validate their own single default representation;
- orbital-disabled targets validate `404`.

This allows one exact rollback attempt and one exact restoration attempt
without retrying a legitimate older contract or adding provider load.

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

Curated dual-representation proof:

- predecessor source:
  `f98252f8a22619c67006e4a7c231eebca430dae2`;
- recorded predecessor Cloudflare version:
  `2891a8b4-8111-4d7c-be93-1d355ebdf289`;
- target-aware rollback run and activated version:
  `36807920596` / `2891a8b4-8111-4d7c-be93-1d355ebdf289`;
- exact current-release restoration run and version:
  `36808295755` / `83b98933-a609-405e-b07c-3e4f4ded46e8`.

Restoration must serve the retained schema-2 KV bundle immediately without
another CelesTrak refresh. The admitted bundle was retrieved at
`2026-10-01T02:17:32.034Z`: schema 2 contained 462 records
(`369 PAY`, `91 R/B`, `2 DEB`) with digest
`ef7abc9080efe0ec338b1b0e516c54b27c75cd8dfb4239fa1f944f16fbbeb443`,
and same-refresh schema 1 contained 156 records with digest
`018ee9ff6c9c161485f37f5a22cfaa5a6fdd2524a4ae7fc49a12947c4478e2e5`.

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
