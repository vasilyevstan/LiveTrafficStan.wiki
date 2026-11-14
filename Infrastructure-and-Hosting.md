# Infrastructure and Hosting

TrackStan is a static-first React application served by one Cloudflare
module Worker. Most provider integrations run in the browser, while the Worker
owns the small set of same-origin boundaries required for production
reliability, privacy, or shared scheduling.

The public name is TrackStan; repository/Worker, provider headers,
storage/history/cache namespaces, immutable icons and root PWA identity
remain compatibility identifiers. The normal shell update changes the
wordmark/install metadata without an origin, storage or installation migration.

## Production topology

The combined default-Relief/concise-menu/direct-view release runs application
`05599569de5280082798835370fa66fe5489fc05`, Worker
`67209a87-2271-49e1-a444-d8b05fe76fa9`, published at 2026-10-25 21:29:55 UTC.
It retains all production inputs, the existing enabled sharing/D1 identity
and atomic protected-secret path. The orbital `from-here` link discriminator
needs no route, schema, TTL/cap/statistics change, migration or new flag.
Relief remains keyless browser hillshade, not geometric terrain or a server
service. [Actual release and bounded public receipt](Release-Operations#default-relief-and-direct-view-links-585587)
distinguish this running application from later receipt-only commits/Wiki,
which do not redeploy it.

Orbital acquisition now uses production-primary Space-Track GP through the
original single DO/SQL authority and KV. The checked source default is
`space-track`, retaining explicit `celestrak` without automatic failover.
Native Cron `17,47 * * * *` checks eligibility; the existing two-hour parent,
actual-Starlink twelve-hour and all physical/source/retry fences remain.
One admitted attempt privately authenticates and reads one GP topic; the
independent qualifier is disabled. No extra service, paid resource, OCI change,
browser credential or raw GP archive is introduced. All existing production
inputs and atomic protected secrets remain. [Receipt and limits](Release-Operations#native-orbital-primary-2026-10-17)
distinguish orbital restoration from the separate aircraft 504.

The primary production origin is:

<https://trackstan.xyz>

The existing origin remains available without a forced redirect:

<https://livetrafficstan.syntal.workers.dev>

The Worker serves:

- the built application assets;
- the fixed aircraft route
  `/api/aircraft/v2/point/{lat}/{lon}/{radiusNm}`;
- the fixed bounded explicit POST routes `/api/find/aircraft` and
  `/api/find/ships`, separate from traffic acquisition;
- the fixed weather route `/api/weather/metar`;
- the bounded fixed train routes `/api/trains/lirr` and `/api/trains/elron`,
  sharing a GTFS decoder with separate 15 s / 60 s successful edge reuse;
- the optional same-origin marine WebSocket route `/api/marine/stream`;
- the fixed photo-metadata route `/api/vessel-photos/{IMO-or-MMSI}`;
- the fixed curated orbital route `/api/orbits/catalog`;
- the fixed bounded Starlink route `/api/orbits/starlink`.

Production deployment is serialized and accepts only the exact current
`main` commit. Cloudflare credentials exist only in the protected
`production` environment. Pull requests and dry runs do not receive the
deployment secret.

The marine route owns one demand-driven SQLite Durable Object, separate from
the orbital coordinator and private aircraft infrastructure. Each supplemental
provider has one shared upstream connection. Vessel/metadata caches are
ephemeral; only operational budget/retry fences persist. Provider keys stay
in protected production and are installed atomically with the checked code.
The Open Waters account identity private key is never deployed.

Workers Free remains a finite shared allocation, not an unlimited hosting
promise. The relay bounds viewers, geographic interests, frames, caches and
pending snapshots, reserves at most 80,000 request equivalents/day, disconnects
idle upstreams and reports exhaustion. One always-active 128 MB object alone
calculates to 11,059.2 GB-s/day against the nominal 13,000 allowance; no paid
upgrade or ingestion on the low-memory aircraft VM is authorized.

The original marine activation recorded an updated-code, marine-disabled
fallback. Subsequent releases can roll back to their enabled-marine
predecessor without losing that history compatibility. Browser database
version 2 preserves existing rows while excluding destructive old readers.
See [Release Operations](Release-Operations) for the actual activation and
rollback receipts, not just a configuration dry run.

Current application source is `4c470cf717fa4c838071e9b823bb742297aa52f2`,
Worker `1516e9d6-90f3-4df6-9377-f1a8fe4199ac`; see
[the focused-Find runtime receipt](Release-Operations#focused-find-and-actionable-navigation-544).
All enabled production inputs, provider boundaries and atomic protected
secrets remain. The immediate compatible predecessor is satellite-search
application`73b426644cd29f75f5016efc49222026c8cff895`, Worker
`d8983827-3cd5-4283-a887-a1a7fd46ce0d`. Wiki/documentation commits do not
redeploy the app. Focused Find changes only the App/UI navigation/presentation
and related tests/docs, not the map, Worker route, provider protocol, quota,
credential, relay version or persistence. Public ISS/Starlink Go/details/Back
and the visible COSMOS old-element reason pass; #545 still needs newer source
elements, not forced GP work. The deployment's strict backup-origin smoke is
distinct from later both-origin exact-static/zero-provider identity checks.

For #449, the immutable OCI relay was activated to that release's exact main
before its Worker. The same egress/authentication and persistent one-in-flight/20s/
Retry-After admission cover both point and exact identifier work; no direct
fallback, reset, new host, binding or credential. Anonymous ship lookup uses
the fixed reviewed Open Waters REST path, not the private live token, and
discards geometry. Browser POSTs prevent search text in resource URLs; no
query-bearing logs or remote-result archive. The maintenance timer stays
disabled/inactive and admission bytes are unchanged across activation.

The prior orbital recovery remains intact. The exact completed
HTTP403 received one reviewed amendment, atomically consumed in the same
producer with full prior state and normal cadence preserved. The ordinary
October 14 06:17Z event restored both fresh publications; actual markers and
selection passed. Another denial reblocks, and inconclusive work remains
physically fenced even under older rollback readers. No new service,
credential, namespace reset or acquisition endpoint was introduced.

Visitor analytics uses the official external manual module/collector, not a
new Worker route/service. The exact primary origin gets one global/EU
`spa:false` beacon; no-transform prevents duplicate account auto-injection.
Fixed read/statistics account operations reuse the existing main-only,
serialized workflow and export only public setup or exact-host aggregate
totals. After authorized manual setup on 2026-10-13, the same-token native
POST returned 204, account mode was verified as `autoInstall:false`, and
new exact-host data appeared after an initial zero result.
[#448](https://github.com/vasilyevstan/LiveTrafficStan/issues/448) records the
resolved external dependency. No app redeployment, broader credential,
denied-write retry, custom collector,
proxy, shared visitor store or deployment-policy project is added.

The earlier modeled-depth milestone remains historical in that receipt.
Fixed anonymous EMODnet/
GEBCO tile/value requests run directly in the browser, with three explicit
static CSP origins and bounded tab-only caches. No Worker depth route,
backend binding, secret, deployment flag, paid source or history store was
added. Existing journey/history/Portnet behavior and every production input
remain. The compatible depth-removal rollback is the accepted #406 journey
application/Worker recorded there, not a reset of private history or install
identity. Documentation-only publication does not redeploy this source.

Historical naming/Center identity (before later releases):

- application source:
  [`bc7c1822`](https://github.com/vasilyevstan/LiveTrafficStan/commit/bc7c18224c4c07b8814a4e33f4b643ff0ccceba4);
- successful naming/Center deployment:
  [37489710479](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/37489710479)
  at `2026-10-06T15:43:11.173Z`;
- full exact-release smoke passed on both origins; normal Chrome also
  verified the actual pre-rename REFRESH APP transition, retained preference
  value/database identity and eight desktop/narrow Light/Dark layouts;
- that Worker's version: `33866cbb-ad29-4361-af0c-ce0842e18a26`;
- its then-compatible enabled-marine rollback, not the current airport-board fallback:
  `2fffb5a1...` / `d4800a30-8303-4180-b591-c744aef9668b`;
- historical same-source marine-disabled fallback:
  `9091ba27-073f-4bb5-acbb-f2ebe395525d`;
- Workers KV namespace:
  `59178d55418247c4bab473b52a5dc07d`.

The public `X-LiveTrafficStan-Release` response header identifies the running
application source.

The short production browser window showed two aircraft `503` responses and
truthful PARTIAL status; both full provider smokes passed. Continuous
provider availability is not claimed. Location permission/keyboard/touch
fixtures were separately run on the identical local candidate source, not
presented as physical-device or actual user-location observations.

The aircraft-flag release changed only rendered country context and is
complete (#340). The `trackstan.xyz` zone and delegation to
`ben.ns.cloudflare.com` / `nora.ns.cloudflare.com` are verified active;
#335 is resolved. The owner removed the two imported parking A records,
resolving [#350](https://github.com/vasilyevstan/LiveTrafficStan/issues/350).
The checked apex binding now serves the app with Cloudflare-managed DNS and
certificate. Registration remains at GoDaddy; no fixed IP, `www`, new Worker
or paid product was added.

The earlier partial deployment `37390093186` and DNS GET 403 in `37392303605`
remain historical evidence in [Release Operations](Release-Operations).
No API DELETE occurred, credential was broadened or denied cleanup retried.
Preferences, permissions, installed apps and private history remain
origin-local and do not automatically migrate. Application/provider/state
contracts are unchanged, and a Worker rollback does not remove the Custom
Domain. Later documentation-only commits are not another deployment.

The private aircraft/provider infrastructure is retained; only reviewed fixed
identifier routes were added for explicit lookup. The earlier
[#174 recovery](https://github.com/vasilyevstan/LiveTrafficStan/issues/174#issuecomment-5980728396)
disabled only `dnf-makecache.timer`: automatic repository-metadata prefetch
stressed the 498 MiB usable guest memory before the outage. Retained logs
contain earlier DNF OOM kills. Kdump's 448 MiB reservation, security agents,
package upgrades, swap, network configuration, relay code and admission were
preserved. One controlled relay-service restart retained admission before the
successful exact-current-main deployment. See [Release Operations](Release-Operations)
for the final recurrence-window record and the
[canonical maintenance procedure](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/oci-aircraft-relay.md#memory-safe-package-maintenance).
The preceding installed Worker was `816506f7...` / `e2b2afaa...`; its original
failed deployment remains historical. The earlier accepted rollback target is atlas source `0972ba8d...` /
`a22bfa09-03fa-40cd-ac76-3915e0e52eea`, not a later docs-only main commit.

Historical atlas release #307 changed no infrastructure or provider protocol. Its private
aircraft smoke encountered the recurring `502` despite a healthy earlier
predecessor baseline. One no-retry, fresh-ETag-fenced diagnostic reboot restored
the recorded relay; all eleven resource groups and cost configuration matched.
The first subsequent probe returned six aircraft at `2026-10-04T08:40:59Z`,
and unchanged attempt 2 passed smoke at `08:43:41Z`.
[The recurrence record](https://github.com/vasilyevstan/LiveTrafficStan/issues/174#issuecomment-5978306226)
does not close #174. The accepted rollback predecessor is #300's
`81178595...` / `79f74a36...`; no new rollback rehearsal is claimed.

Historical floating-header release #300 changed no infrastructure or provider protocol.
Its predecessor baseline already showed the aircraft-only `502`; one
fresh-ETag-fenced exact-instance recovery restored valid JSON at
`2026-10-04T00:12:34.414Z`. All eleven before/after resource hashes and cost
configuration matched. Unchanged attempt 2 passed smoke at `00:13:26.611Z`.
[The recurrence record](https://github.com/vasilyevstan/LiveTrafficStan/issues/174#issuecomment-5974933051)
does not claim a permanent #174 fix. Its immediate application rollback was
#291's `cd05a38f...` / `89313ed1...`; no new rollback rehearsal is claimed.

Historical minimal UI release #291 changed no infrastructure or provider protocol.
Attempt 1 encountered the known private-aircraft `502`; one exact-instance,
fresh-ETag-fenced diagnostic reboot restored real JSON at
`2026-10-03T20:53:57.430Z`. All eleven before/after resource groups and cost
configuration matched. The same deployment job passed full smoke at
`20:55:36.196Z`. #174 remained open at that point for a durable diagnosis.

That release's immediate predecessor #288 is `2d11e3e...` /
`ce0dffd2-a22a-48d9-95a8-695e814c4c5e`; its attempt-2 success at
`19:54:45.336Z` followed marked admission backoff without a reboot.
Reachable admission is not evidence for restarting the VM.

Historical UI release #282 also changed no infrastructure or provider protocol. Attempt 1
exposed the known private-aircraft `502`; one recorded-instance diagnostic
reboot recovered real JSON at `2026-10-03T15:58:39.121Z`. All eleven before/
after resource groups and cost configuration matched, and unchanged attempt 2
passed complete smoke. #174 remains the underlying reliability workstream.

Protected predecessor rollback
[37129586003](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/37129586003)
passed for `bba0bf4f...` / `146e74df-c960-4a41-bc0c-6d5b9fa0d660`.
[Restoration 37129687283](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/37129687283)
returned the then-current #275 source `d565b562...` /
`e9e473d1-fac5-4594-b62b-7ba68573efeb` and passed full smoke. Both
Starlink representations retained byte-identical bodies, digests, ETags, and
the fresh `2026-10-03T14:17:23.055Z` publication. KV/coordinator namespaces,
Cron, cadence state, secrets, and the relay were not reset. Later docs-only
commits do not change the running application SHA.

The earlier #275 deployment attempt `37120958690` published its exact source but isolated the
documented aircraft-only private-relay `502`; direct ADSB.lol and non-aircraft
surfaces were healthy. One exact-instance diagnostic reboot progressed
`STOPPING` at `11:54:26Z`, `STARTING` at `11:55:12Z`, and `RUNNING` at
`11:55:46Z`; bounded probe 6 returned real JSON at `11:57:37Z`. The unchanged
canonical run then passed. The matching aircraft relay remains source
`18082a1e...` with `1f9a2fd...` retained as its relay rollback target.

## Aircraft private relay

The browser never contacts an arbitrary aircraft host. The same-origin Worker
validates the exact ADSB.lol point-route shape, canonical coordinates, and
1-54 NM radius, then forwards the request through a Cloudflare VPC Service
binding.

The bound service reaches a private OCI relay over an authenticated Cloudflare
tunnel. The relay remains loopback-only on the VM and permits only the fixed
ADSB.lol origin and aircraft point route. Browser credentials and arbitrary
headers are not forwarded.

Aircraft transport is independent from marine, orbital, weather, search, and
static context. A relay or upstream failure therefore produces a truthful
aircraft error without removing the other layers.

Only a relay-local rejected admission carries
`X-LiveTrafficStan-Relay-Status: admission`. The relay strips any provider
copy, the Worker forwards only the reviewed marker, and production smoke
retries only a marked exact-release `503` with numeric 1-30 second
`Retry-After`, `no-store`, and no CORS. It allows at most twelve attempts,
330 seconds of admission sleep, and nine minutes end to end; redirects,
provider `503`, provider `429`, and malformed policy fail immediately.

The exact relay deployment used the checked `deploy-release.sh`, verified all
four immutable file hashes, preserved the secret and admission state, switched
`current` to `18082a1e...`, retained `1f9a2fd...` as `previous`, and returned
exact loopback health with an active and enabled systemd service. A bounded
public proof then returned real aircraft JSON, marked local
`503 Retry-After: 20`, and real JSON after the advised wait.

## Shared orbital snapshot

Browsers never contact CelesTrak. One protected production scheduler refreshes
the fixed ordered `visual`, `stations`, `weather`, `gnss`, and `science`
groups through matching GP and SATCAT URLs:

```text
Cloudflare Cron
  -> SQLite Durable Object cadence coordinator
  -> ten fixed sequential CelesTrak GP/SATCAT requests
  -> complete validated schema-2 union
  -> exact pre-substitution schema-1 visual snapshot
  -> one internal bundle / one final Workers KV write
  -> GET /api/orbits/catalog with fixed representation negotiation
  -> browser propagation worker
```

Current production configuration:

- Cron: `17 */2 * * *`;
- Workers KV namespace:
  `59178d55418247c4bab473b52a5dc07d`;
- schema-2 publication key: `orbital:catalog:v2:curated-v1`;
- retained read-only schema-1 key: `orbital:catalog:v1`;
- Durable Object class: `OrbitalCatalogCoordinator`;
- catalog endpoint: `GET /api/orbits/catalog`;
- schema-2 catalog ID/source contract: `celestrak-curated-v1` / `2`;
- immutable bootstrap:
  `/orbital-data/curated-2026-09-30-v1/catalog.json`, 462 records
  (`369 PAY`, `91 R/B`, `2 DEB`), 239,460 bytes, canonical digest
  `5cb57fdeaa99dc585dc6c16e1548aa6e5bd05217f23b28c6ae205b96ee70bde6`,
  file SHA-256
  `9716c21b171085c66f48f57396aec745917e7f30211dc48f4f4f94d3687d6159`;
- fixed schema-2 media type:
  `application/vnd.livetrafficstan.orbital-catalog+json;version=2`.

The updater admits at most one ordinary start every two hours. Each group must
join completely before union; identity/type conflicts and equal-epoch
propagation conflicts fail the entire refresh. The exact visual schema-1 member
is derived from the already-fetched validated visual pair before a newer
cross-group propagation winner can replace its fields. One successful refresh
writes the internal publication bundle once or publishes neither public
representation. The retained v1 key and immutable v1/v2 visual assets are
never reset.

The literal route defaults to the newest valid schema-1 candidate among the
bundle, retained v1 KV, and immutable v1/v2 assets. Only the exact fixed vendor
`Accept` selects schema 2. Public bodies remain their existing schemas; the
internal envelope is never exposed. Each representation has a distinct weak
digest ETag and conditional `304`, responses carry `Vary: Accept`, and the
other representation's validator returns `200`. Equal newest retrieval times
with different digests fail closed.

Browser reads never trigger upstream work. The updater performs no immediate
retry loop, preserves the last complete bundle on failure, never logs provider
payloads, and sends no viewport, Home, geolocation, selection, cookie,
authorization, or incoming browser header to CelesTrak.

Immediate release proof served fresh default schema 1 from retained KV and
negotiated schema 2 from the immutable bootstrap. The first ordinary atomic
bundle publication was retrieved at `2026-10-01T02:17:32.034Z`:

- schema 2: source `kv`, 462 records (`369 PAY`, `91 R/B`, `2 DEB`), digest
  `ef7abc9080efe0ec338b1b0e516c54b27c75cd8dfb4239fa1f944f16fbbeb443`,
  weak ETag
  `W/"ef7abc9080efe0ec338b1b0e516c54b27c75cd8dfb4239fa1f944f16fbbeb443"`;
- same-refresh schema 1: source `kv`, 156 records, digest
  `018ee9ff6c9c161485f37f5a22cfaa5a6fdd2524a4ae7fc49a12947c4478e2e5`,
  weak ETag
  `W/"018ee9ff6c9c161485f37f5a22cfaa5a6fdd2524a4ae7fc49a12947c4478e2e5"`.

Both public responses had the same retrieval instant, their own conditional
`304`, distinct ETags, cross-representation conditional `200`,
`Vary: Accept`, and an exact schema-1 visual-population match. The internal
bundle remained hidden. All publication verifier checks passed at
`2026-10-01T02:25:11.854Z`.

The `00:17` scheduled invocation arrived just before the prior two-hour gate
opened at `2026-10-01T00:17:35.578Z` and truthfully returned `not-due`. The
ordinary `02:17` invocation produced the atomic publication. No manual refresh
and no browser/on-demand provider request was used; the ordinary scheduler
alone initiated acquisition.

The expected schedule uses roughly twelve coordinator requests and at most
twelve successful KV writes per day, within the included Cloudflare
allowances. The feature does not enable a paid fallback.

## Orbital enrichment static assets

Nine official descriptions, one Wikidata CC0 community record and separate
Starlink service context are compiled from manifest `2026-10-07-v1`; they add no Worker,
KV, Durable Object, Cron, provider request, or retained state. The only two
images are immutable Static Assets:

- `/orbital-enrichment/2026-10-07-v1/norad-20580.jpg` — 46,716 bytes,
  SHA-256 `adcf73f7e244cfa5f2053b4e0e61d5399278b9f1832d030f3fda618d40cee78e`;
- `/orbital-enrichment/2026-10-07-v1/norad-25544.jpg` — 48,741 bytes,
  SHA-256 `19b0fc48542f8c543f01a85aced18aadb2bbc162ac8144741d22dd066a2a40f6`.

The preceding immutable paths remain intact. Both byte-identical images stay
outside the PWA shell. Selection fetches the exact same-origin
path through the bounded browser loader; only bytes that pass exact status,
media-type, length, and digest checks become session Blob URLs. Browser hover
and `/api/orbits/catalog` cannot initiate an image fetch, and the runtime never
contacts NASA unless the user follows an ordinary source or policy link.

Rollback is application-byte-exact. No enrichment database, namespace,
trigger, credential, provider endpoint, or migration survives independently
of the selected application source. Rights or identity correction uses a new
manifest/path or removes the reviewed record; immutable published bytes are
not edited in place.

## Deployment and rollback

The production workflow records:

- exact application SHA;
- Cloudflare Worker version;
- orbital enablement and Cron state;
- KV namespace and coordinator binding;
- snapshot schema, digest, retrieval time, count, and source;
- full production smoke;
- the previous releasable identity.

The coordinated curated-catalog release is exact source
`538edd25afa49f62c13e93745b322099f662791d`, deployed by run
`36788698617` as initial version
`83b98933-a609-405e-b07c-3e4f4ded46e8`. PRs #231 through #235 delivered the
vessel symbols, source contract, browser discovery, ancestry synchronization,
and release.

The current map follow-up release is exact source
`560a9bb409a92036996e391500ec36b1d7b0e728`, merged through #246 and deployed
by run `36887715303`, successful attempt 2, as version
`6b6043b8-3a14-49c0-8af3-b5843f8eb09f`. Attempt 1 published version
`45cccadf-0456-4812-aed3-54286886a3c0` but smoke isolated the known OCI
guest/network `502`: the new release header and non-aircraft surfaces were
healthy, and no Worker/relay source had changed. The supported diagnostic
reboot produced `STOPPING -> STARTING -> RUNNING`; four bounded probes remained
`502`, then real aircraft JSON returned. The exact same authorized deployment
inputs passed build, deployment, complete smoke, and recording on attempt 2.

The smaller-marker release is exact source
`9e1d8c23f9047d0bf57b12bd4abc7d5fcae90f63`, merged through #253 and deployed
by run `36908605830`, successful attempt 2, as version
`d83f68ae-907e-4b2d-a086-00b4fde00372`. Attempt 1 again isolated the unchanged
private-relay guest/network `502`; the exact release, deployment checks, and
Static Assets were healthy. The supported diagnostic reboot moved through
`STOPPING -> STARTING -> RUNNING`; bounded probes reached real exact-release
aircraft JSON, and the same authorized source and inputs passed complete smoke
on attempt 2. Public Chrome then proved every vessel class at
22/24/30/37 CSS px with one map lifecycle and zero fixture-added protected
requests.

The traffic-recovery release was exact source
`bba0bf4f7a69939e3c07fbeb24470fa959f6f20a`, merged through #267. Canonical
run `36996396517` first deployed exact source but met the known independent OCI
aircraft-path `502`; one `DIAGNOSTICREBOOT` restored real aircraft JSON after
four bounded probes. Unchanged run `36997137283` then met one separate AWC
METAR `504` after aircraft passed, and unchanged run `36997443034` passed the
complete smoke as version `63e5a14d-7115-44aa-9386-36b13b5ff91d`.

Protected run `36998162009` restored predecessor source `9e1d8c23...` and
version `d83f68ae-907e-4b2d-a086-00b4fde00372`; target-aware smoke passed.
Protected run `36998245095` restored that exact release as version
`146e74df-c960-4a41-bc0c-6d5b9fa0d660`; both orbital routes and full smoke
passed. KV, the named coordinator, cadence rows, private relay secret, Tunnel,
and relay source remained intact; no standalone secret mutation or manual
provider refresh was used.

The ordinary `2026-10-02T12:17Z` scheduled event preceded the Starlink row's
exact `20:40:03Z` boundary. The public route observation at `12:17:59.818Z`
remained the immutable bootstrap with GP retrieval `08:40:03Z`,
SATCAT/publication `08:40:05Z`, population 11,125, sample 150, the canonical
digest, and matching weak ETag.

The first eligible ordinary `22:17Z` event completed the fixed pair and one
final KV publication without manual acquisition. A read-only route request at
`22:17:59.998669Z` completed after `22:18Z` and still returned the bootstrap;
the first request strictly after the observer target, at
`22:19:00.327863Z`, returned exact release `bba0bf4f...`, `source=kv`, GP
retrieval `22:18:01.730Z`, SATCAT retrieval/publication `22:18:02.211Z`,
serve time `22:19:00.626Z`, population 11,125, sample 150, and digest/weak
ETag
`3cd7476fd7d42aed1772a85d4f81c27322c73b088bf58ff217e39454f425f0d7`.
The exact 74,962-byte body and response headers were retained with SHA-256
`beddf705cd549e11411447ebc0db9ca587144007a150cc52e035fc4aba7453db`
and `be232df809d63a4c0617cf2df6cf16529d1d9bbcddfdd6a0ec1c1c93da3160d7`.

Rollback also restores deployment-level trigger state. A pre-orbital target
cannot directly orphan the provisioned SQLite Durable Object class. The
rollback workflow therefore rebuilds that exact target source and assets with
an unreachable compatibility export while installing no orbital binding, KV
binding, or Cron.

The real proof is:

- pre-orbital target:
  `3370dfe3f1cc2614feff894643ed865978ec7edc`;
- compatibility rollback run:
  [36488117751](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/36488117751);
- compatibility Worker version:
  `1cb4a5e2-2f62-4d48-8b6f-9089dbb03e3c`;
- restored current-main run:
  [36488245592](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/36488245592);
- restored Worker version:
  `0138d581-2162-491a-bcb5-619a97cf31fb`.

During rollback, `/api/orbits/catalog` returned `404` and no orbital trigger or
binding remained. Restoration recovered the catalog, KV, coordinator, Cron,
aircraft relay, aircraft photos, and plausible routes.

The schema-2 compatibility release repeats the forward/backward proof without
deleting or rewriting either namespace:

- predecessor source:
  `f98252f8a22619c67006e4a7c231eebca430dae2`;
- recorded predecessor version:
  `2891a8b4-8111-4d7c-be93-1d355ebdf289`;
- rollback run / activated version:
  `36807920596` / `2891a8b4-8111-4d7c-be93-1d355ebdf289`;
- restoration run / restored version:
  `36808295755` / `83b98933-a609-405e-b07c-3e4f4ded46e8`.

The byte-exact rollback target for the current map follow-up is source
`538edd25afa49f62c13e93745b322099f662791d` and version
`83b98933-a609-405e-b07c-3e4f4ded46e8`.

Smoke feature-detects the checked-out target contract. Dual targets validate
default schema 1 plus negotiated schema 2, `Vary: Accept`, distinct ETags,
cross-representation behavior, and both validators. Schema-2-only and
schema-1-only targets validate their own single default representation without
statically dereferencing newer exports. Orbital-disabled targets require the
target `404`. This keeps rollback bounded and avoids repeated provider work.

## Related pages

- [Architecture](Architecture)
- [Configuration](Configuration)
- [Orbital Tracking](Orbital-Tracking)
- [Data Providers, Licensing, and Attribution](Data-Providers-Licensing-and-Attribution)
- [Troubleshooting and Provider Failure Modes](Troubleshooting-and-Provider-Failure-Modes)
- [Release Operations](Release-Operations)
