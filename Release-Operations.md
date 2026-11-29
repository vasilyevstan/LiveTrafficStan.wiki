# Release Operations

## Application review and curation follow-up, 2026-11-29

Checked release [#771](https://github.com/vasilyevstan/LiveTrafficStan/pull/771)
merged `dev` head `8c932d8fb572172f5f79009a4b1ac2f6aac63dad` into `main` as
merge commit and running application/Worker SHA
**`e4fbef103189585c34e19dc98a0179c26240beb5`**. This follows the earlier
#765 release receipt below; later documentation/Wiki commits do not redeploy or
replace this runtime.

The release includes the twenty accepted #747–#764 remediations plus the
approved #735 curation follow-up. Exact-head Validation
[46269586721](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/46269586721),
canonical `push:main` Validation
[46269768386](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/46269768386),
and serialized production deployment
[46269960819](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/46269960819)
passed. The production profile retains the private OCI relay, Space-Track
orbital/Starlink catalogs, marine supplementation, airport boards and object
sharing. No provider activation, credential rotation, location persistence or
automatic curation mutation was introduced.

| Receipt field | Verified value |
| --- | --- |
| Active Cloudflare version | `1bcfad83-3844-4999-9051-00010cf55d76` |
| Prior active version | `5ea85ea1-775e-4ec2-830d-fa1d0ded4256` |
| Prior known-good version | `018f2650-24ec-4522-9f6f-089ee066e03f` |
| Prior application source | `5832cb0fab6b5a39d172249b3ca72927615588fb` |
| `index.html` SHA-256 | `176660aed3a2c5193402b23dd1f5f057f6bd49e7c189f0bd798792e7dca81458` |
| `sw.js` SHA-256 | `5f589ab3beac40d7c259e0885cf6c924522287fa93a35488d1637e280ea1677d` |
| Static asset byte identity | `recorded-verified` |

One bounded post-relay smoke passed all eight groups: static assets, aircraft,
METAR, airport boards, orbital catalog, Starlink catalog, Digitraffic REST and
Digitraffic MQTT. Static bytes matched the recorded hashes.

OCI Run Command
`ocid1.instanceagentcommand.oc1.eu-frankfurt-1.amaaaaaa3fxuwoqaafq3ebdcspmxkce3wdb26q4yr54kfana3yqzz534owua`
completed `SUCCEEDED`, exit 0. Provider-free health verified the exact `e4fbef1`
release and active/enabled service; current and previous symlinks identified
`e4fbef1` and `5832cb0`. The relay token fingerprint was unchanged. Admission
state remained non-empty with the same owner/group/mode and 51-byte size, but
its checksum changed during activation; byte identity is not claimed. No
explicit reset or token rotation was run.

The posted read-only Space-Track v3 receipts report v5/449 and digest
`9cb9f08da23a5d54d17826e330febd8e776b9edac295bdd0876ed117d09e0eda`. The 14:17
receipt reports retrieved/published time **2026-11-29T14:17:28.515Z**; the
later 14:49 receipt reports **2026-11-29T12:17:28.515Z** for the same digest.
Raw bodies and headers for both observations could not be recovered. On e4,
the snapshot digest input includes both timestamps, while the route emits
snapshot timestamps separately from an independently generated `Served-At`.
Thus both publication-time claims cannot describe the same snapshot digest;
neither time is independently verified, and `Served-At` must not be used as a
snapshot timestamp. The v5/449 values are observer-reported; e4 bundles v6/443,
but that reference is not verified as the served snapshot. No acquisition was
forced and production smoke was not repeated.

The reported v5/449 reference ID matches the reference bundled by prior
application SHA `5832cb0fab6b5a39d172249b3ca72927615588fb`; e4 bundles v6/443.
The exact e4 source traces the configured `17,47 * * * *` schedule through
`runScheduledOrbitalCatalogRefresh`, the `OrbitalCatalogCoordinator` Durable
Object, and `refreshSpaceTrackCatalog`, which imports the bundled reference
and writes the same curated KV key served by the route. Deployment run
[46269960819](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/46269960819)
checked out e4, configured `space-track`, and reported the active e4 Worker
version. No alternate production writer for this key exists in the checked
repository.

The reported 14:17 publication time is unverified, so there is no verified
14:17 write to attribute. The reported snapshot has no producer release
identity, and Worker observability is disabled. Do not infer an alternate
writer or new post-deployment write from the timestamp discrepancy. The 14:49
receipt reports the 14:47 e4 coordinator run published Starlink but marked
curated publication `not-attempted`; it does not identify the producer of the
reported v5 data. Keep #735 served-v6/443 open. See
[Cloudflare's code-update behavior](https://developers.cloudflare.com/durable-objects/deployments/durable-objects-code-updates/).
The configured schedule is `17,47 * * * *`; **16:47 UTC** is only the next
nominal admission window, not a confirmed curation publish. The existing
300 km runtime rejection, all-or-nothing publication, 24-hour snapshot expiry
and two-hour refresh remain unchanged. The create-only monthly review reminder
next runs **2026-12-01 11:17 UTC** and does not fetch provider data or mutate
membership.

L2-05 remains access-blocked: deployed Cloudflare zone rules were not inspected,
and a `403` does not prove that protections are absent; no limiter was added.
L2-06 remains deferred: the retained profile does not establish a V8
isolate-heap peak or production memory-limit safety. The #735 maintenance
policy is implemented, but v6/443 is not verified as the served snapshot.
Keep the criterion open until a normal publication and its producer are
verified. No forced transition or rollback was performed.

## Application-review remediations (#746), 2026-11-29

This is the historical #765 receipt for the preceding runtime. Its L2-01
status below records what remained unresolved then and is superseded by the
current receipt above.

[Release #765](https://github.com/vasilyevstan/LiveTrafficStan/pull/765)
merged accepted fixes #747–#764 from dev
`d2a0d4a069e3d9749a3874f1360d0096674891dc` with a merge commit and preserved
persistent dev. Running application/Worker source is
**`5832cb0fab6b5a39d172249b3ca72927615588fb`**, built at
**`2026-11-29T04:35:17Z`**. Exact release-head validation
[46225141974](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/46225141974)
and canonical push-main validation
[46225274038](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/46225274038)
passed.

Serialized exact-main production
[46225430070](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/46225430070)
published active Cloudflare version **`5ea85ea1-775e-4ec2-830d-fa1d0ded4256`**.
Prior active and prior known-good versions were separately recorded; both
are **`018f2650-24ec-4522-9f6f-089ee066e03f`**, application
`d6ff14164df53ebebb71c4be2a12200255a3566f`. The explicit existing production
profile and protected credentials were retained. No pending environment
approval was observed, and no gate or wait timer was bypassed.

All eight bounded smoke groups passed: static assets, aircraft/private relay,
METAR, airport boards, orbital catalog, Starlink catalog, Digitraffic REST
and MQTT. Static-byte identity is **build-verified**, with version metadata:

- index.html SHA-256:
  `ba84ce122860ccf84b8fe026a2bf27d675b5600ba3bba3be2089ea369d85fc4b`
- sw.js SHA-256:
  `434e938fbb21128c68f532fa441382dd0e28ee8ccd4413cf3e267b0eaef28592`

This is the first production use of the new deployment identity receipt,
not a rollback drill. The older prior version has no retroactively invented
byte hashes: rollback verifies its active version and release SHA and marks
byte identity unverified, restoring the target's own cron/D1 resources.
No rollback, credential rotation, admission reset, or state migration occurred.

OCI Run Command `lts-release-5832cb0` succeeded, exit 0. The existing installer
verified exact relay/server/unit checksums and activated the full application
SHA above. Provider-free health reported that SHA and `status: ok`, service
active/enabled, current release `5832cb0…` and previous release `d6ff141…`.
The credential environment/admission path were retained, with unchanged
admission-state inode across activation; no token rotation or state reset.
One connection-refused readiness poll preceded healthy startup. Passing
ordinary aircraft smoke was not treated as proof of relay alignment.

[Issue #746](https://github.com/vasilyevstan/LiveTrafficStan/issues/746)
retains the complete accepted-finding evidence. At this earlier release,
L2-01 remained blocked under #735 for reviewed orbital curation policy; L2-05
awaited deployed-zone edge-rule evidence; and L2-06 awaited real workerd
CPU/peak-memory profiling. The current #735 follow-up and L2-05/L2-06
dispositions are recorded above. Later receipt-only documentation/Wiki commits
leave the running application unchanged; earlier receipts remain historical.

## Compact map credits, 2026-11-24

Application and relay are **`d6ff14164df53ebebb71c4be2a12200255a3566f`**.
Feature [#744](https://github.com/vasilyevstan/LiveTrafficStan/pull/744)
was released through merge-commit [#745](https://github.com/vasilyevstan/LiveTrafficStan/pull/745);
persistent dev remains. Final publication at **19:02:13 UTC** is Cloudflare
version **`018f2650-24ec-4522-9f6f-089ee066e03f`**, through
[deployment 45463640028](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/45463640028),
attempt 2. All eight smoke groups passed at **19:02:21 UTC**. Feature, dev,
release and exact-main validation passed; no checks or feature flags changed.

Actual Chrome acceptance on **https://trackstan.xyz/** began at
**19:03:42 UTC**. At 320x640, 390x844, 853x640 and 1280x840, both themes kept
credits collapsed on cold load, theme replacement and resize. The opened line
measured 280x17.6875 px on phones and 237.171875x11.6875 px at larger widths,
with no text clipping. Native touch/mouse/keyboard toggles, full Sources
credits and one unchanged map canvas passed, with no runtime exceptions.
The response header and browser release label matched the full SHA; the
loaded entry asset was `index-CQjbzF_I.js`. Screenshots were inspected.

Attempt 1 remains failed: it published version
`b4c4809c-6b4a-4545-a8a8-fa37ed84b6df`, but aircraft smoke rejected an admission
response carrying the old relay release SHA. The preliminary assumption that
a UI-only release needed no relay activation was wrong for this contract.
The relay files were byte-identical; the existing checksum-verified activator
aligned their release identity to current main, retaining the token and
admission-state file. OCI Run Command `lts-relay-deploy-d6ff141` succeeded,
exit 0, with exact-SHA health and active/enabled service. The original
production job then passed with unchanged inputs.

The prior known-good rollback target remains application/relay
`4dd1fb496c092b609fb03a929702c9671cb948f8`, Cloudflare version
`dd38ccbb-3751-426c-b779-dbb55def2f37`. No rollback was executed.
[Issue #743](https://github.com/vasilyevstan/LiveTrafficStan/issues/743)
holds the acceptance record. This Wiki update does not change the running
application SHA; earlier release records below remain historical.

## ADSB.fi migration and repair acceptance, 2026-11-20

Published at **06:49:24 UTC**: application and immutable relay
**`272775896fc4603fbf2463fb0898cfb2226b3935`**, Cloudflare version
**`5d65e407-d657-41ad-bd75-2051cb34aa89`**, through canonical
[deployment 44690363389](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/44690363389),
attempt 1. Migration [#726](https://github.com/vasilyevstan/LiveTrafficStan/pull/726)
head `e6d257266cde9b13c1dbbc2e48e75b3c6b8bb63a` merged as dev
`f212c3d3c99e430833889e68c76391ac46d32d81`; merge-commit release
[#727](https://github.com/vasilyevstan/LiveTrafficStan/pull/727) preserved dev.
Final feature Validation `44689023292`, dev `44689307514` and release PR
`44689411561` passed. No standalone main Validation event was emitted;
the unchanged canonical deployment itself checked exact current main and
passed prepublication lint/typecheck, all **253 files/3,124 tests**, data,
build and exact Worker dry-run gates. Nothing was bypassed.

Strict smoke **passed at 06:50:55 UTC**: static assets, Aircraft, METAR,
airport boards, orbital catalog, Starlink catalog, Digitraffic REST and MQTT.
The exact aircraft diagnostic was
`Aircraft wide-view probe passed delivery=oci-private-relay status=200 bytes=11606 duration_ms=81092`.
Existing bounded admission/retry policy is unchanged. The application artifact
was deployed; the PWA-retirement branch and failure-only rollback warning were
correctly skipped. GitHub-hosted runner `GitHub Actions 1000045827` was used,
not an Azure runner VM.

Actual protected OCI point-egress qualification returned HTTP200, 1,121 bytes
in 310 ms, with `ac`, millisecond `now`, and seconds-based ages. A separate
v2 exact-identity request returned a successful-empty compatible envelope.
The sanitized fixture uses synthetic aircraft identities/positions. The
user authorized the free-only networking prerequisite: the existing home-region
Always Free Micro's included ephemeral public IP on its primary VNIC, stable
across stop/start; stateful IPv4 HTTPS egress via the existing Internet Gateway;
private Object Storage via the existing Service Gateway. Oracle's All Services
SGW/IGW route incompatibility required that explicitly approved workaround.
No new public application/SSH ingress, NAT, VM, volume, account, key or paid
resource was added. Existing IPv6/Tunnel/platform rules remain.

Hash-pinned relay activation completed at **06:46:23 UTC**, exit0/full footer,
health reporting exact SHA, active/enabled, and expected relay/server hashes.
Credentials/admission state were retained. Two startup connection-refused
readiness polls preceded the final healthy result; they are not hidden.
Previous immutable relay/application `9080e204...` remains rollback evidence.
Prefer the updated database-v3 reader for rollback; older readers must not
recreate/delete retained history.

The earlier [deployment 44580363661](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/44580363661)
attempt1 remains **failed**, despite publishing `9080e204...` at
2026-11-19 17:45:54 UTC as version
`12c9d61d-e743-4df2-88f5-2a2374e2e436`. Its aircraft failure was exactly
`Private aircraft relay returned an unsafe Retry-After: 299 seconds (allowed 1-30; local admission; attempt 1)`.
Static assets passed; METAR, boards, orbital, Starlink, Digitraffic REST/MQTT
were not run. Later success does not rewrite it.

[#714](https://github.com/vasilyevstan/LiveTrafficStan/issues/714),
[#684](https://github.com/vasilyevstan/LiveTrafficStan/issues/684),
[#709](https://github.com/vasilyevstan/LiveTrafficStan/issues/709) and
[#606](https://github.com/vasilyevstan/LiveTrafficStan/issues/606) are
production-accepted and closed, reusing their existing deterministic/browser
evidence. [#725](https://github.com/vasilyevstan/LiveTrafficStan/issues/725)
is completed. [#724](https://github.com/vasilyevstan/LiveTrafficStan/issues/724)
is superseded/not-planned, not an explained ADSB.lol access cause; no support
report was submitted. [#500](https://github.com/vasilyevstan/LiveTrafficStan/issues/500)
remains open for its unresolved historical 504 cause. Earlier #545/#624/#717
dispositions remain unchanged. This Wiki publication does not redeploy or
change the running application SHA.

## Fleet train models and Elron train details, 2026-11-14

Published at **22:36:58 UTC**: application
**`449f578bd41236e20209436bb1f833ce3f1cd95c`**, Worker
**`b0567718-ed8c-4ad3-9d5b-cbc5159da439`**, through
[deployment 43648269522](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/43648269522)
attempt 2. Feature [#715](https://github.com/vasilyevstan/LiveTrafficStan/pull/715),
head `c8fef7e`, squash-merged to dev as `373b927`; merge-commit release
[#716](https://github.com/vasilyevstan/LiveTrafficStan/pull/716) preserved dev.
Feature [43647862381](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/43647862381),
dev [43648051502](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/43648051502),
release-PR [43648099813](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/43648099813)
and exact-main [43648257398](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/43648257398)
Validation all passed on GitHub-hosted Ubuntu. No protection was bypassed and
persistent dev remains.

Attempt 1 published the same exact source as Worker
`d1c6241e-3223-4f21-a77e-e269adb6a8a2`, then its strict smoke failed only on
aircraft: the private relay's local admission `503` with `Retry-After: 18`
persisted through bounded retries. The release changes no aircraft code, so the
unchanged run was rerun as documented, not rolled back; attempt 2 passed full
smoke for assets, aircraft, METAR, airport boards, orbital/Starlink catalogs and
Digitraffic REST/MQTT.

The release adds five original, logo-free Blender trainsets selected only from
source-reported fields: `train-flirt` (Elron), `train-pendolino` (Fintraffic S),
`train-intercity` (Fintraffic IC/PYO), `train-us-push-pull` (MBTA and LIRR
diesel/coach ranges) and `train-us-emu` (LIRR M7/M9). Unknown, freight and
other services keep the generic models. The reproducible GLB has 27 models,
5,016 triangles, 118,720 bytes and SHA-256
`d11c2039159e9273c9839353e21a8ba0719a789783365a9c217c5675f746fabe`.
Elron now reads the bounded public `map_data.json` through the Worker, adding
train number, line, departure/arrival times, delay and last stop with explicit
"not an official API and not endorsed by Elron" provenance. No train photos are
shown because no per-train photo source exists.

At production, `/api/trains/elron` returned `200` with the release marker, and a
real browser rendered Elron 147 "(Tartu) Tapa - Tallinn" as `train-flirt`;
selection showed the train number, line, 23:54 EET departure, 00:43 EET arrival
and last stop Kitseküla on build `449f578`.

Rollback predecessor: application
`a6de7fb7260ce57923765f15b5598f9bc9c2ad2a`, Worker
`6a411d6e-cc39-45db-89b2-abc83f7970b3`. Restore that pair to remove fleet models
and Elron trip details without a preference, Home or history migration. No new
rollback exercise is claimed. This Wiki receipt does not redeploy or change the
running application SHA.

## Elron trains and visibility, 2026-11-14

Published at **19:59:04 UTC**: application
**`a6de7fb7260ce57923765f15b5598f9bc9c2ad2a`**, Worker
**`6a411d6e-cc39-45db-89b2-abc83f7970b3`**, through successful
[deployment 43634878701](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/43634878701).
Feature [#711](https://github.com/vasilyevstan/LiveTrafficStan/pull/711),
head `c432420433d6bd83db081784b5cfcdcfab658885`, merged to dev as
`97d96b58652527aadca9b208674bca9b36455a26`; merge-commit release
[#712](https://github.com/vasilyevstan/LiveTrafficStan/pull/712) preserved dev.
Feature [43634304603](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/43634304603),
dev [43634499672](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/43634499672),
release-PR [43634542358](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/43634542358)
and exact-main [43634750947](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/43634750947)
Validation all passed. No protection was bypassed, persistent dev remains,
and only the merged feature remote branch was removed. These jobs used
GitHub-hosted Ubuntu, no Azure runner VMs; final guardrails passed with no
runner leftovers.

The release adds the fixed community Elron route and one-minute source cadence,
with stable service-date/trip identity and explicit unofficial provenance/
unspecified feed licence. It changes only train readability: approximately
29 x 10 CSS px overview bodies instead of 24 x 6, stronger dots and earlier
labels. No provider clock, guessed train number, GPS collection, new
dependency, secret, binding or infrastructure migration is introduced.

Strict deployment smoke passed for assets, aircraft (including the 135 NM
wide-view check), METAR, airport boards, orbital/Starlink catalogs and
Digitraffic REST/MQTT on the Worker origin. At **20:00:26 UTC**, the public
`https://trackstan.xyz/api/trains/elron` returned the exact release marker,
`no-store` JSON and **14 reports**, all **2.6-5.6 seconds old** at receipt.
One real browser GET then rendered a current train south of Tallinn in a
390 x 844 / DPR 3 dark phone layout. Tap opened its details with native
observation time, no invented course and full provenance. All six live-browser
checks passed, with no other train feed, visitor coordinates/credentials or
runtime errors. Fixture-based before/after and 60,000 ms cadence measurements
remain distinct from this current-feed evidence.

Production settings remain aircraft photos=true, private OCI aircraft relay,
flight routes=true, orbital=true, Starlink=true, Space-Track source,
marine supplementation=true and airport boards=true, plus existing
object-sharing configuration and atomic protected secrets.

Rollback predecessor: application
`f91d14551ea0a0f573a9dcbf4c355c4fdbbf8415`, Worker
`e68ac6a5-103c-443b-8017-f8654aa74b08`. Restore that pair to remove Elron and
restore prior marker sizes without a preference, Home or history migration.
No new rollback exercise is claimed. This Wiki receipt does not redeploy or
change the running application SHA.

## Train credits and orbital reference v3, 2026-11-14

**Published at 16:39:30 UTC:** application
**`f91d14551ea0a0f573a9dcbf4c355c4fdbbf8415`**, Worker
**`e68ac6a5-103c-443b-8017-f8654aa74b08`**, through successful
[deployment 43616705836](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/43616705836).
Features [#706](https://github.com/vasilyevstan/LiveTrafficStan/pull/706)
(head `7a64b4a8babe541b5efcd6e00de8ed4f94271612`, dev squash
`629e9e12205e4db764601bd076196fe9db0228f7`) and
[#707](https://github.com/vasilyevstan/LiveTrafficStan/pull/707)
(head `4a0a0caabe9f202e1ddba2dc3d2de57fab30550d`, dev squash
`ec6b1400422c57cd2c2cc0a6b6f07e342100bed8`) were promoted through merge-commit
release [#708](https://github.com/vasilyevstan/LiveTrafficStan/pull/708),
preserving persistent `dev`. Exact-feature
[Validation 43614542490](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/43614542490)
and [43615954414](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/43615954414),
dev [Validation 43614778375](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/43614778375)
and [43616173009](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/43616173009),
release-PR [Validation 43616330964](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/43616330964)
and exact-main [Validation 43616530909](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/43616530909)
passed.

Two production reports drove it. The expanded map credits listed all four train
feeds in every view, including Tallinn where none applies, and covered 23-46%
of a phone's visual viewport ([#705](https://github.com/vasilyevstan/LiveTrafficStan/issues/705)).
ORBITS said the orbital catalog was too old to model safely
([#683](https://github.com/vasilyevstan/LiveTrafficStan/issues/683)): the last
complete curated snapshot (`2026-11-05T13:17:29.550Z`) had passed the 24-hour
hard expiry because the ordinary curated attempt started
`2026-11-12T20:17:27.684Z` returned 459 of 460 pinned records and published
nothing.

The credits now name only the feeds whose rail-network rectangles overlap the
settled view, only while TRAINS is on outside HISTORY and captured views; the
expanded box is capped at 40% of the visual viewport and the mobile shell uses
0.72rem text. Reference `curated-reference-2026-10-17-v3` removes NORAD 28485
(SWIFT) and 67687 (LEOPARD), leaving 458 IDs, on CelesTrak SATCAT decay records
and an audit of all 460 IDs against `satcat.csv` that found exactly those two.
The five low-orbit objects that remain pinned have no decay record and are
tracked in [#709](https://github.com/vasilyevstan/LiveTrafficStan/issues/709).

Workflow smoke passed 8/8 (static assets, aircraft, METAR, airport boards,
orbital catalog, Starlink catalog, Digitraffic REST and MQTT). Its aircraft
wide-view probe returned `200` from the private OCI relay after 141,891 ms,
the relay's global admission wait rather than an ADSB.lol outage (#500).

A post-deploy real-browser check against `https://trackstan.xyz` (Tallinn,
expanded credits) measured the credits box at 97 px / 17% of the visual
viewport at 320x568 (was 180 px / 32%), 82 px / 10% at 390x844 (222 px / 26%),
82 px / 21% at 844x390 (180 px / 46%), 67 px / 8% at 700x800 (182 px / 23%)
and 40 px / 4% on a 1280-px desktop; overflow cases stay at or under 40%. 23
scenarios and the live-update checks passed (217 PASS, 0 FAIL).

**Native curated data recovered at 2026-11-14T17:47:28.966Z** through the
first ordinary admitted curated attempt after deployment: schema 3, reference
`curated-reference-2026-10-17-v3`, 458 complete records, digest
`77c60cfc22f50a1a65bf5efe666de513eec15f40ea8e2281e655d54be661cf6f`.
The response reports `last-curated-publication: fulfilled`; ISS 25544, Hubble
20580 and Tiangong 48274 are present, and retired 28485/67687 are absent.
The 17:17 Cron did not acquire before the two-hour eligibility timestamp, so
the ordinary 17:47 tick performed recovery. No forced acquisition, partial
publication, deadline reset, shorter cadence or expiry extension was used.

The browser baseline reproduced the expired curated catalog on desktop and
phone. After recovery, actual Chrome acceptance passed Find and Go for all
three targets on measured Light 1280x900 desktop and Dark 390x844 phone:
matching NORAD details, camera movement, no runtime/console errors, zero
startup catalog reads with ORBITS off, and one catalog read after enabling
(or at startup with the saved on preference). Typing/Search/Go added no reads.
Aircraft/marine were fixtured and other providers blocked for this orbital
check; it is not an acceptance claim for those providers or physical phones.

Representation correction: an earlier no-`Accept` curl probe saw the retained
schema-1 visual snapshot dated 2026-10-17. The app's native schema-3 media
preference instead saw the expired 460-record v2 snapshot dated 2026-11-05.
Recovery above is established against the native representation, not a
legacy response or the independently healthy Starlink channel.

[Production receipt](https://github.com/vasilyevstan/LiveTrafficStan/pull/708#issuecomment-6882566947).
This Wiki-only record does not change the deployed application SHA.

Rollback target: application `bf1c2790e6cb74c309311911059a48fcf962d929`,
Worker `0464b701-a6fb-4ac0-a8da-1bf4b53a2576`.

## Live trains, 2026-11-14

**Published at 14:19:34 UTC:** application
**`bf1c2790e6cb74c309311911059a48fcf962d929`**, Worker
**`0464b701-a6fb-4ac0-a8da-1bf4b53a2576`**, through successful
[deployment 43604148759](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/43604148759).
Feature [#702](https://github.com/vasilyevstan/LiveTrafficStan/pull/702)
(head `6bf30214b66afcf44f4cf647c72072f3caa6d619`, dev squash
`b66f3b5c2bbdaf0e58b66496259dbe177c4bd054`) was promoted through merge-commit
release [#704](https://github.com/vasilyevstan/LiveTrafficStan/pull/704), preserving persistent `dev`. Exact-feature
[CI 43603696187](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/43603696187), release-PR
[Validation 43603945133](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/43603945133) and exact-main
[Validation 43604089693](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/43604089693) passed.

TRAINS, on by default, shows real-time Fintraffic, Entur, MBTA and MTA LIRR
positions with unbranded 3D train and freight models from zoom 9. Workflow
smoke passed, including the aircraft wide-view probe through the private OCI
relay. On both production origins, `GET /api/trains/lirr` returned `200`
JSON with `no-store` and 49 vehicles; `POST` returned `405` and a query
string `400`. The CSP allows the three direct train origins.

A post-deploy real-browser check against `https://trackstan.xyz` used live
train feeds. Helsinki showed 10 trains from Fintraffic only, with models at
all 5 on-screen anchors; selection, theme rehydration, TRAINS off/on and
HISTORY passed. Long Island showed 27 trains from the LIRR route only. No
coordinates or credentials were sent, and no CSP or train errors occurred.
[Receipt](https://github.com/vasilyevstan/LiveTrafficStan/pull/704#issuecomment-6878758813).

Rollback target: application `14239e47f1a0a9b6b0cc2cbeb3f8633c1451a0f4`,
Worker `3a0cfc9f-1855-4f23-b50b-357261d20de3`.

## Aircraft flags beside lifted models, 2026-11-13

**Published at 15:55:01 UTC:** application
**`cb1cdf9ef572bec2e9a1a97b83503a099a96fdba`**, Worker
**`b5275d0c-b93a-4f28-9fb5-04d45e55676a`**, through successful
[deployment 43457071246](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/43457071246).
Feature [#693](https://github.com/vasilyevstan/LiveTrafficStan/pull/693)
(head `efb495124913421f3fa238b1166ad2ac168f64d4`, dev squash
`e083712b574c4e1a94c87b3fd2e54fd346b068ba`) was promoted through merge-commit
release [#694](https://github.com/vasilyevstan/LiveTrafficStan/pull/694),
preserving persistent `dev`. Exact-feature, dev and release-PR validation
passed, followed by exact-main
[Validation 43456721347](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/43456721347).

Production feedback reported aircraft flags on the ground below airborne 3D
models. The model layer now draws aircraft flags beside the lifted model from
the existing bundled artwork; the flat aircraft flag is hidden only while
aircraft models are active. Vessel flags, flag rules, providers and fallbacks
are unchanged. Workflow smoke passed 8/8, and a post-deploy real-browser check
against production measured flags 29-41 px from their models at any altitude.

Rollback target: application `44efbbf9d1dc599cbdbc9eb27bc9f3cad44290e9`,
Worker `58610bea-74c2-4240-a480-1dc9c8985c74`.

## Wide overview ships and featured spacecraft models, 2026-11-13

**Published at 15:33:40 UTC:** application
**`44efbbf9d1dc599cbdbc9eb27bc9f3cad44290e9`**, Worker
**`58610bea-74c2-4240-a480-1dc9c8985c74`**, through
[deployment 43452820034](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/43452820034).
Its first attempt failed on a transient Cloudflare API error (10002) before
publication. The release header was confirmed unchanged before only the
failed job was rerun; the second attempt published and passed smoke 8/8.
Feature [#691](https://github.com/vasilyevstan/LiveTrafficStan/pull/691)
(head `aeb0f257aa073468b53c7737245eae5ec0d1217e`, dev squash
`f67a07ede3c2f83dd4b78e5c7af4cac87f46ae4f`) was promoted through merge-commit
release [#692](https://github.com/vasilyevstan/LiveTrafficStan/pull/692) after
exact-main
[Validation 43452428700](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/43452428700).

Overview ships became wider and shorter through an area-preserving stretch
capped at 3.5 times longer than wide, and the ISS and Hubble gained dedicated
models selected only through the exact reviewed featured identity. Rollback
target at the time: application `3643b1949cd17b36bbae5beee391eb89acd16ed4`,
Worker `df5d0a10-5989-4c07-8300-8a25b703688a`. Superseded as live by
`cb1cdf9e` above.

## Compact ship overview models, 2026-11-13

**Published at 13:59:55 UTC:** application
**`3643b1949cd17b36bbae5beee391eb89acd16ed4`**, Worker
**`df5d0a10-5989-4c07-8300-8a25b703688a`**, through successful
[deployment 43438346962](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/43438346962).
Feature [#689](https://github.com/vasilyevstan/LiveTrafficStan/pull/689)
was promoted through merge-commit release
[#690](https://github.com/vasilyevstan/LiveTrafficStan/pull/690), preserving
persistent `dev`. Accepted feature head
`397c516f3b86f2e0f3bd60e89f6e64a0192068f7`, dev
`2bc2689fa2122cfa4ad71cd500d033aff73b4bb8`, and deployed main have identical
trees. Exact-feature, dev and release-PR validation passed, followed by
exact-main [Validation 43438034486](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/43438034486).

Production feedback identified excessively long overview ships. Their base
screen-size floor is now 34 instead of 42 CSS px, approximately 19% shorter.
Uniform scaling preserves mesh proportions, reported vessel dimensions,
physical altitude and naturally larger close-up size. Aircraft and orbital
floors remain 40/28/40/30; flags, badges, fallback icons and model assets are
unchanged. Compact hull height required an eight-unit globe depth offset for
vessels only, while all other groups retain four. Depth/color pass parity,
state cleanup and native map occlusion remain intact; no geometry lift,
depth clearing or culling bypass was introduced.

Local 238 suites / 2,960 tests and required checks passed. Rendered fixture
acceptance covers both themes, desktop DPR 1/2, 390x844 mobile and 315x517
narrow touch, dense and pitched harbors, selection and theme/context
restoration. Painted CSS lengths changed: cargo 54.24 to 43.63, passenger
64.37 to 51.97, pleasure craft 33.82 to 27.41 and moored mobile cargo
49.50 to 40.50. Both isolated hulls remain complete across Auto zooms
10.5-11.9 and Flat. Native extrusion fully occludes the neighbor and removal
restores it. Four-group tests preserve aircraft/orbital offsets. The GLB is
unchanged at 60,680 bytes; runtime gzip is 13,484 bytes; the atomic shell
is 18 URLs / 3,930,740 bytes.

Workflow smoke passed at 14:00:03 UTC on the Worker origin. Separate unchanged
strict smoke also passed all eight checks on `https://trackstan.xyz`: static
asset byte equality, aircraft, METAR, airport boards, orbital catalog, Starlink,
Digitraffic REST and MQTT. The public invalid aircraft route returned HTTP 400,
`no-store` and the exact deployed release SHA.

Production settings retain the private aircraft relay, photos, plausible
routes, curated/Starlink Space-Track catalogs, marine supplements, airport
boards and object sharing. No provider, credential, storage, licensing or
privacy behavior changed. The prior verified rollback target is application
`a18de9709d773a884551c03ee093c2387c06e836`, Worker
`96b7fb95-a378-435d-a657-4e90b100cfa8`, recorded below with its distinct
publication and initial-smoke outcomes. No rollback or migration occurred.
This Wiki revision is separate from the running application SHA.

See [3D Traffic Models](3D-Traffic-Models) and the
[canonical compact-ship acceptance](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/development-and-testing.md#compact-vessel-overview-follow-up).

## Readable 3D models and complete hulls, 2026-11-13

**Published at 09:25:59 UTC; verified by 09:28:03 UTC:** application
**`a18de9709d773a884551c03ee093c2387c06e836`**, Worker
**`96b7fb95-a378-435d-a657-4e90b100cfa8`**, through
[deployment 43401077903](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/43401077903).
Feature [#687](https://github.com/vasilyevstan/LiveTrafficStan/pull/687)
was promoted through merge-commit release
[#688](https://github.com/vasilyevstan/LiveTrafficStan/pull/688), preserving
persistent `dev`. Source `dev` was
`90e2716baab8cf3cd1270d9f9dd70c8ac2c12a3d`; the accepted feature head was
`bc3f420eaf0ee89f0fa671fe57abad75803bdcc8`, with an identical tree.
Exact-main Validation
[43400845469](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/43400845469)
passed before deployment.

**Publication and smoke are separate outcomes.** The deployment step
succeeded, but the workflow remains failed because its immediate smoke
received an aircraft response whose release SHA did not match the deployed
source. It stopped before the remaining provider checks. The public invalid
aircraft route subsequently returned the expected new release header.
Without changing source, loosening checks or redeploying, the unchanged
`scripts/smoke-production.mjs` then passed all eight checks against both
`https://livetrafficstan.syntal.workers.dev` and `https://trackstan.xyz`:
static asset byte equality, aircraft, METAR, airport boards, orbital catalog,
Starlink, Digitraffic REST and MQTT. This later verification does not
reclassify the failed workflow as green. The initial mismatch's cause was
not established; no release regression was demonstrated.

The UI-requested readability floors are 40 CSS px aircraft, 42 vessels,
28 ordinary orbital, 40 featured orbital and 30 Starlink, retaining existing
traffic marker scaling. Painted cargo beam grew 6.51 to 10.75 CSS px,
passenger 7.42 to 12.24, pleasure craft 6.69 to 10.97. Proportions, actual
altitude and natural close-up size remain unchanged. The same map/UI expert
closed both tanker hull-continuity findings in final Light/Dark images.
Camera-relative globe projection plus a fixed four-depth-buffer-unit
zero-slope offset preserves complete hulls. Native extrusion occlusion,
both rendering passes and GL cleanup are covered; neither depth testing
nor culling is disabled.

Local 238 suites / 2,957 tests and all required checks passed. Rendered
acceptance covers both themes, desktop/narrow touch, Auto/Flat, selection,
clustering, theme/context restoration and both orbital populations. At
405 aircraft + 306 vessels, DPR 2, frame p50/p95/max was
16.6/18.9/22.1 ms; model render CPU 0.1/0.2/0.7 ms. The unchanged GLB
is 60,680 bytes; the model runtime is 13,471 gzip bytes; the atomic shell
is 18 URLs / 3,930,665 bytes.

Production settings retain the private aircraft relay, photos, plausible
routes, curated/Starlink Space-Track catalogs, marine supplements, airport
boards and object sharing. No provider, credential, storage or privacy
behavior changed. The prior verified rollback target is application
`7d163d8f5eea70b7d3803efb0ba739e0f9675607`, Worker
`70fa95f3-3152-45ed-8c30-c43585950929`, recorded below. No rollback or
migration occurred. This Wiki publication is separate from the running
application SHA.

See [3D Traffic Models](3D-Traffic-Models) and the
[canonical acceptance](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/development-and-testing.md#3d-model-readability-follow-up).

## 3D traffic models at real altitude, 2026-11-13

**Published 2026-11-13 at 07:30:12 UTC:** application
**`7d163d8f5eea70b7d3803efb0ba739e0f9675607`**, Worker
**`70fa95f3-3152-45ed-8c30-c43585950929`**, through successful
[deployment 43386006987](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/43386006987).
The workflow verified exact current `main`; production smoke passed at
07:30:22 UTC. Feature [#685](https://github.com/vasilyevstan/LiveTrafficStan/pull/685)
was promoted by checked release
[#686](https://github.com/vasilyevstan/LiveTrafficStan/pull/686).
The release source on `dev` was
`9c4b0d65f5b9f629259f5553375180d28106568b`; exact-main Validation
[43385802346](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/43385802346)
passed before deployment.

The release adds 18 original aircraft, vessel and orbital models in a 60,680-byte
GLB and one persistent WebGL2 custom layer. Browser evidence covered both
themes, flat/globe views, desktop and narrow mobile touch, style/context
restoration, model selection and heavy load. At 405 aircraft and 306 vessels,
DPR 2 frame intervals were 16.6/18.7/20.0 ms p50/p95/max; model-layer render
CPU was 0.1/0.3/0.9 ms p50/p95/max.

Production inputs preserve the existing private aircraft relay, photos,
plausible routes, curated orbital and Starlink catalogs using Space-Track,
marine supplements and airport boards. No provider protocol or cadence,
credential, location or privacy behavior changed. The only new runtime asset is
the same-origin GLB, included in the offline shell.

The verified previous live baseline was application
`dd0d97082fbbb99bda9036c21162f9e293ec756e`, Worker
`059d79e0-59f1-42d2-a7bf-aa34da996f11`, from successful
[deployment 42100449581](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/42100449581).
That is the compatible rollback target if a release regression is demonstrated.
No rollback drill, migration or data clearing occurred. This Wiki publication
does not replace the running application SHA; later documentation-only commits
remain distinct from the deployed application.

Canonical model details:
[architecture](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/architecture.md#3d-traffic-models-682),
[licensing](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/data-sources-and-licensing.md#3d-traffic-models-682)
and [acceptance](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/development-and-testing.md#3d-traffic-models-acceptance-682).

## Aircraft capture Save and complete Ships In view (#670)

**Published 2026-11-03 at 20:56 UTC:** application
**`c25a2229b9880ba13018b10920b2d2ffe2852e03`**, Worker
**`6cd79cf8-36c2-40dd-908a-f8b7453c7979`**, through successful
[deployment 41716867580](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/41716867580).
Feature [#670](https://github.com/vasilyevstan/LiveTrafficStan/pull/670),
required tree-neutral ancestry [#672](https://github.com/vasilyevstan/LiveTrafficStan/pull/672)
and release [#671](https://github.com/vasilyevstan/LiveTrafficStan/pull/671)
preserve the accepted feature tree. Final dev was
`efb1218b33834e34f803befac9208b3ac4427484`; exact-main Validation
[41716585889](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/41716585889)
passed. The sync used the configured admin merge path after checks solely to
retain ancestry; no protection setting or accepted source bytes changed.

Aircraft capture adds identity-only Save/Remove, not a stored view or Share.
Ships lists all filtered unexpired viewport ships on 20-row pages, with
unknown measurements last by MMSI. Local 230 suites / 2,861 tests and required
checks passed. Real rendered fixture acceptance covered desktop/mobile/narrow
Light/Dark, native touch, later-page ship halo, paging focus, unchanged camera
and source requests, 44px captured actions and identity-only Saved records.
No live-provider/physical-device inference is made from those fixtures.

Production inputs remain unchanged: private aircraft relay, photos, plausible
routes, orbital/Starlink Space-Track, marine supplementation, airport boards
and existing object sharing are enabled. Both Worker-origin workflow smoke and
public `trackstan.xyz` smoke passed all eight checks (assets, aircraft, METAR,
boards, orbital, Starlink, Digitraffic REST and MQTT).
An initial custom-domain smoke used the wrong local build flags and stopped
at asset comparison; rebuilding with exact production flags resolved it,
without changing or redeploying production.

Compatible rollback is prior application
`66c1f091d85f75fa7b599c20aafb032a6c5fc339` / Worker
`9891714b-8ca1-42ab-9126-72e83403f37c`. No rollback drill, migration or
data clearing occurred. This Wiki-only publication does not replace the
running application SHA. Earlier releases below remain historical.

## Truthful METAR unavailability and complete smoke diagnostics (#667)

**Published on 2026-11-03 at 00:46 UTC:** application
**`66c1f091d85f75fa7b599c20aafb032a6c5fc339`**, Worker
**`9891714b-8ca1-42ab-9126-72e83403f37c`**, through successful
[deployment 41555015994](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/41555015994).
Checked implementation [#667](https://github.com/vasilyevstan/LiveTrafficStan/pull/667),
required tree-neutral ancestry [#669](https://github.com/vasilyevstan/LiveTrafficStan/pull/669)
and release [#668](https://github.com/vasilyevstan/LiveTrafficStan/pull/668)
retain accepted tree `7bcd4c3335cde9c940e51bbf57eae7179bc2e774`.
Exact-main Validation
[41554791494](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/41554791494)
passed before deployment. No protection setting changed.

The user selected retaining failed smoke for persistent METAR unavailability.
A final exact-release, policy-qualified `504` now runs all remaining existing
checks sequentially and reports each result, without turning the run green.
Later check failures take precedence; other errors retain normal fail-fast
behavior and explicit not-run coverage. Publication and rollback success are
recorded separately from smoke. The earlier two-attempt, 60-second-spaced
retry and 90-second budget remain unchanged, as do all successful-response,
identity and security requirements. No browser or Worker behavior changed.

All required local commands passed (230 test files / 2,852 tests). Independent
planning reviews used GPT-6.1 Sol, Claude Opus 5.5 and Grok 4.7. Direct Worker
evidence resolved the timeout-provenance disagreement: forwarding an upstream
504 is possible, so status/headers/body wording do not prove an internal
timeout or a defect-free release.

The canonical deployed smoke reported all eight checks passed: assets,
aircraft, METAR, airport boards, orbital catalog, Starlink catalog, Digitraffic
REST and MQTT. A provider-free invalid-input request on `trackstan.xyz`
returned `400` with the exact new SHA. No duplicate full provider smoke or
injected live outage was performed; persistent-504 continuation is proven by
deterministic fixtures and nonzero child-Node exit evidence.

The prior fully successful production is `8478c57d76b951ef33c99ca45c81939661e0bdeb`,
Worker `ef6ea374-b747-4e89-887a-b4599c57a309`, deployment `41530946167`.
No rollback was performed for this release. Revert #667 through checked PRs
to restore fail-fast diagnostics while retaining the earlier #665 retry.
Historical failures remain failed. This Wiki receipt is documentation, not
another deployed application SHA.

See the canonical
[METAR smoke contract](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/troubleshooting.md#deployment-metar-checks)
and [deterministic testing guide](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/development-and-testing.md).

## Bounded METAR deployment timeout recovery (#665)

**Published on 2026-11-02 at 21:44 UTC:** application
**`8478c57d76b951ef33c99ca45c81939661e0bdeb`**, Worker
**`ef6ea374-b747-4e89-887a-b4599c57a309`**, through successful
[deployment 41530946167](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/41530946167).
Implementation [#665](https://github.com/vasilyevstan/LiveTrafficStan/pull/665)
and checked release [#666](https://github.com/vasilyevstan/LiveTrafficStan/pull/666)
passed their exact-head checks. Release mergeability became clean after CI;
no ancestry-repair PR or protection bypass was needed.

The preceding deployment `41513087458` published application `c1ebd61` but
failed when METAR returned `504` after the proxy's eight-second deadline.
A bounded investigation subsequently received valid `200` from production
in 320 ms and directly from AWC in 141 ms. This was a transient provider
timeout, not evidence that the details or orbital-focus release was absent.
The historical failed run remains failed.

Deployment smoke now allows one retry after 60 seconds only for an
exact-release `504` with `no-store`, plain-text content, `nosniff`, no CORS
and no `Retry-After`. It cancels the failed body, logs the retry and keeps a
90-second total METAR deadline. Wrong/missing release, other errors,
provider retry guidance, unsafe response policy and persistent timeouts
still fail. A real `200`/`204` must satisfy every existing payload and
boundary check. Browser requests, the eight-second proxy deadline and all
production feature flags are unchanged.

All required local commands passed (230 test files / 2,823 tests), including
deterministic measurements of the full 60-second spacing and 90-second cap.
The canonical deployment smoke passed on `livetrafficstan.syntal.workers.dev`;
the same complete smoke passed separately on `https://trackstan.xyz` for
the exact SHA above. Both live METAR requests succeeded on the first attempt;
no production timeout was injected or claimed as retry-path evidence.

The preceding published Worker is `72c10155-32ea-4356-b5f4-771f5dfc9b1b`
(`c1ebd611e1e66b956f8d35c468d26f291db175c6`), whose original post-deploy
check failed. The earlier fully successful deployment is `293e082` / run
`41365201142` / Worker `159dba86-1d1d-4562-b2fb-7f42c0556dd5`. Reverting
the smoke repair restores its previous one-attempt policy; it does not
change application or proxy behavior. See the canonical
[METAR deployment-check contract](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/troubleshooting.md#deployment-metar-checks).

## Consistent aircraft and ship details (#661)

**Published on 2026-11-01 at about 23:00 UTC:** application
**`293e082defbcf128982453b735c45ff338a0e2ec`**, Worker
**`159dba86-1d1d-4562-b2fb-7f42c0556dd5`**, through successful
[deployment 41365201142](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/41365201142).
Feature #661 (`4666336`), zero-tree ancestry sync #663 (merge commit) and
checked release #662 passed exact-SHA Validation.

Aircraft and ship inspectors share one layout: photo, then route, then facts,
with no status prose. Ship route is the AIS Destination/ETA; vessel photo
status cards, retry button and AIS-lag footer are gone; the View-from-here
disabled reason lives in the icon title; aircraft metadata renders only an
available record. Details photo controllers make one fresh lookup on
reselection after a transient failure without a provider retry time; hover
memory and `Retry-After`/`429` blocking are unchanged.

Public production acceptance (Chrome CDP, coarse pointer): ship MEGASTAR at
1920x1080 renders photo/route/facts at DOM order 2/9/17 in a 365x420 px panel
(7% of the viewport) with visible "Pjotr Mahhonin · Wikimedia Commons ·
CC BY-SA 4.0 · modified" credit and Destination/ETA rows; 390x844 gives a
374x306 px panel. Aircraft details show no "Metadata unavailable" or
View-from-here prose; the AX tree keeps the reason as the button description.
All actions are 44x44, with one scroll owner, one MapLibre canvas and no
horizontal overflow. The map-experience reviewer's retry and stale-docs
findings were fixed before release.

The preceding `55b0c29` deployment (41355236397) did publish Worker
`b0fdb64a-5601-469f-942f-01a94e86aa0e` but failed strict smoke on an
intermittent upstream METAR `504`; this release's smoke passed. All incumbent
production inputs remain enabled. Rollback: redeploy `55b0c29` (Worker
`b0fdb64a-5601-469f-942f-01a94e86aa0e`) or the last fully smoked `0878fe6`
(Worker `1e08a073-5908-48e0-bd42-68e11e98226d`).

## Compact detail inspectors and successful-only enrichment

**Published on 2026-11-01 at about 21:42 UTC:** application
**`0878fe6e3296993a020745582636d6cfbb25e56d`**, Worker
**`1e08a073-5908-48e0-bd42-68e11e98226d`**, through successful
[deployment 41353221040](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/41353221040).
Feature #656, tree-neutral ancestry repair #658 and checked promotion #657
deliver the generalized compact-inspector follow-up. Candidate Validation
41352320172, initial release Validation 41352530944, ancestry Validation
41352717597, synchronized exact-head Validations 41352907025/41352910978 and
exact-main Validation 41353044734 passed.

All non-Settings object/detail inspectors now use bounded responsive geometry.
Pause/Play, Return, Hide path, View from here, Show path, Save, Share and Close
use accessible 44x44 header icon controls rather than action-only body or
second rows. Captured aircraft/orbital controls remain reachable while compact.
At 315px portrait and the 568px landscape surface, identity keeps a separate
compact header line while every action stays together in one row.

Selected-aircraft route/photo enrichment now renders only on success above
telemetry. Routes show Departure and Destination only. Photos show the complete
unchanged source-linked image plus required visible photographer/source credit.
Idle, loading, unavailable and error states create no empty card, retry control
or explanatory prose. Provider controllers, privacy/caching boundaries,
MapLibre ownership and independent traffic lifecycles are unchanged. Existing
aircraft zoom-out support remains 250 km / 135 NM transport while marine/local
coverage remains 100 km.

Public production acceptance measures 364.8x420 px (7.39% viewport area) at
Tesla-like 1920x1080 and 299x250 px at 315x517. The narrow header retains 273
px of visible identity. Every measured control is 44x44, selection opens
without a second click, the body has one scroll owner, no tested profile has
horizontal overflow or another MapLibre canvas, and the narrow view retains a
hit-tested 120x120 map square. The repository map-experience reviewer found two
release-blocking issues during review; complete contained photo rendering and
narrow/landscape identity width were corrected before validation and release.

All incumbent production inputs remain enabled: `application`,
`oci-private-relay`, aircraft photos and routes, curated orbital and Starlink
catalogs with `space-track`, marine supplement, airport boards and object
sharing. Exact-main verification, protected-secret cleanup, strict smoke and
the bounded OCI aircraft probe passed.

The immediate compatible rollback is application
`57551c65d30a230ea2bfea44816586e33997ace0`, Worker
`5b08a0df-947a-4f25-8be8-4857fc5db4c6`, from deployment 41338854875.
Earlier receipts below remain historical qualification and rollback evidence.

## Pointer-independent compact Tesla traffic details (#649)

**Published on 2026-11-01 at about 18:54 UTC:** application
**`57551c65d30a230ea2bfea44816586e33997ace0`**, Worker
**`5b08a0df-947a-4f25-8be8-4857fc5db4c6`**, through successful
[deployment 41338854875](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/41338854875).
Feature #653, zero-tree ancestry repair #655 and checked promotion #654 deliver
the physical-Tesla follow-up. Exact candidate Validation 41338099634,
release Validations 41338257056 and 41338607849/41338611818, and ancestry
Validation 41338469580 passed.

The real Tesla browser did not reliably advertise `pointer: coarse`, so compact
nonmobile traffic details now depend on workspace geometry and the existing
mobile-workspace boundary instead. Show path, View from here, Save, Share and
Close share the heading's top-right area rather than consuming a second row.
The phone contract, fact-first body order and one-scroller/one-map ownership are
unchanged.

Public production acceptance measures 364.8x420 px (7.39% viewport area) at
1920x1080 with either fine- or coarse-pointer reporting, 340x331.2 px (12.22%)
at 1280x720 and 340x320 px (17.71%) at 1024x600. All five controls remain
44x44, selection opens without a second click, and no tested profile has
horizontal overflow or another MapLibre canvas. The repository map-experience
reviewer returned PASS on the final source and production evidence.

All incumbent production inputs remain enabled: `application`,
`oci-private-relay`, aircraft photos and routes, curated orbital and Starlink
catalogs with `space-track`, marine supplement, airport boards and object
sharing. Exact-main verification, protected-secret cleanup, strict smoke and
the bounded OCI aircraft probe passed.

The immediate compatible rollback is application
`374dc6e594d03e2725c1d30f4e3df795612d9df9`, Worker
`f1dff182-9297-4f3a-a6fa-7836310f335c`, from deployment 41328072629.
Earlier receipts below remain historical qualification and rollback evidence.

## Historical coarse-pointer compacting attempt (#649)

**Published on 2026-11-01 at about 16:48 UTC:** application
**`374dc6e594d03e2725c1d30f4e3df795612d9df9`**, Worker
**`f1dff182-9297-4f3a-a6fa-7836310f335c`**, through successful
[deployment 41328072629](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/41328072629).
Feature #650, necessary zero-tree ancestry #652 and checked promotion #651
preserve accepted tree `2466f218b447cb9d9d10af5c1b8d5aea2391d83e`.
Exact candidate Validation 41327631187, ancestry Validation 41327775732 and
synchronized exact-head Validations 41327892744/41327898815 passed.

All prior production inputs remain enabled: `application`,
`oci-private-relay`, aircraft photos and routes, curated orbital and Starlink
catalogs with `space-track`, marine supplement, airport boards and object
sharing. Publication, protected-secret cleanup and strict smoke passed. The
bounded OCI wide-view aircraft probe returned HTTP 200, 8,336 bytes in 549 ms.

Production Chrome acceptance measures selected traffic details at 364.8x420 px
(7.39% viewport area) on 1920x1080 coarse/Tesla-like geometry and 340x320 px
(17.71%) at 1024x600. Both expose core traffic facts before optional
route/photo enrichment, retain all five 44x44 path/view/save/share/close
actions, one body scroller, one MapLibre canvas, no second click and no
horizontal overflow. These browser measurements qualify responsive geometry,
not every physical vehicle browser.

The immediate compatible rollback is application
`65722933dee5a4ba3d8ca9106107d079d3124e0d`, Worker
`f8c395a4-6e93-4319-9959-b9e343c62b89`, from deployment 41293967379.
This Wiki publication does not redeploy or replace the running application SHA.
Earlier receipts below remain historical qualification and rollback evidence.

## Aircraft View from here low-altitude rides (#645)

**Published on 2026-11-01 at about 09:39 UTC:** application
**`65722933dee5a4ba3d8ca9106107d079d3124e0d`**, Worker
**`f8c395a4-6e93-4319-9959-b9e343c62b89`**, through successful
[deployment 41293967379](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/41293967379).
Feature #645 (source `8345ec9`), docs receipt #646 and checked promotion #647
preserve the accepted release tree. Promotion `validate` 41293668043 passed and
GitHub reported #647 CLEAN even though the previous squash commit is not an
ancestor of `dev`, so no ancestry repair was created; the merge-tree result
equals dev tree `ed94dc2`. Exact-main Validation 41293811664 passed. The #645
merge into `dev` used the owner bypass only for the merge-method rule; required
`validate` passed (rule suite 4837107488).

All prior production inputs remain enabled: `application`,
`oci-private-relay`, aircraft photos and routes, curated orbital and Starlink
catalogs with `space-track`, marine supplement, airport boards and object
sharing. Publication, protected-secret cleanup and strict smoke passed, and the
in-workflow suite ran 2,784 tests. The bounded OCI wide-view aircraft probe
returned HTTP 200, 11,984 bytes in 645 ms. No environment gate was pending.

Real production Chrome acceptance at 315x517 used live Heathrow traffic read
from the app's own aircraft responses. DAL33 at 290 m, below the former 300 m
floor, offered View from here with no disabled reason and entered
`vertical-perspective` at zoom 14.95 and pitch 76 with buildings pinned to full
`render_height`. A real Return click restored globe, zoom 10, pitch 0, the DAL33
selection, entry-button focus and the zoom building ramp. `406a3e` at 274 m
also entered and drew. Releasing the emulation mid-ride resized it to 1920x993,
where the eye could not be drawn, and it returned with "The map cannot draw a
view this close to the ground." while restoring the ramp, projection, pitch
limit and field of view. One page-load aircraft poll received the relay's
designed `503` with `Retry-After`; the next poll returned 200 with 37 aircraft.

The immediate compatible rollback is application
`f7a45c7765d98386376b33b372a99f015de122ab`, Worker
`784dc407-c8e4-4a8c-94c5-d0062f479a1c`, from deployment 41255502147.
Documentation-only commit/PR #648 and this Wiki publication do not redeploy or
replace the running application SHA. Earlier receipts below remain historical
qualification and rollback evidence.

## Compact responsive traffic panels (#641)

**Published on 2026-11-01:** application
**`f7a45c7765d98386376b33b372a99f015de122ab`**, Worker
**`784dc407-c8e4-4a8c-94c5-d0062f479a1c`**, through successful
[deployment 41255502147](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/41255502147).
Feature #642, necessary zero-tree ancestry #644 and checked promotion #643
preserve the accepted release tree.

All prior production inputs remain enabled: `application`,
`oci-private-relay`, aircraft photos and routes, curated orbital and Starlink
catalogs with `space-track`, marine supplement, airport boards and object
sharing. Publication, protected-secret cleanup and strict smoke passed. The
bounded OCI wide-view aircraft probe returned HTTP 200, 693 bytes in 446 ms.

Real Chrome acceptance covered 739x1047, 390x844, 390x568, 568x320, 844x390,
1024x600, 1280x720, 1920x1080 and 1920x1200. At the reported 739x1047 size,
ordinary aircraft selection opened expanded on the first click; the inspector
measured 400x306 px (15.8% viewport area), all five path/view/save/share/close
targets measured 44x44 px, and one body scroller, one MapLibre canvas and no
horizontal overflow remained. The 568x320 live provider returned no aircraft,
so that run proves the truthful empty/paused In view geometry, not selected
aircraft interaction. Tesla-like wide acceptance verifies that In view sizes to
content rather than retaining the former blank 620px body.

The immediate compatible rollback is application
`5a35de847592af6c478dd3ec939ff31cde7e1715`, Worker
`59044b6e-59e7-4e81-aaf2-bd7cb731c5a6`, from deployment 41246128984.
Documentation-only commit/PR #646 and this Wiki publication do not redeploy or
replace the running application SHA. Earlier receipts below remain historical
qualification and rollback evidence.

## Compact aircraft details and wider aircraft views (#636)

**Published on 2026-10-31 at 22:01 UTC:** application
**`5a35de847592af6c478dd3ec939ff31cde7e1715`**, Worker
**`59044b6e-59e7-4e81-aaf2-bd7cb731c5a6`**, through successful
[deployment 41246128984](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/41246128984).
The bounded 135 NM production probe through `oci-private-relay` returned HTTP
200, 7,021 bytes in 556 ms, and the complete production smoke passed.

Feature #638, necessary zero-tree ancestry #640 and checked promotion #639
preserve the accepted release tree. Exact-main Validation 41246031233 passed.
The OCI relay was deployed first at source
`c91aa09332bef0fe85552e84f0a4cb823797800a`; checksum verification, active and
enabled service state, and exact matching health passed. The previous relay
release `b54962f3cce89ea4757e4b47c829b895ebadc863` remains the relay rollback
predecessor.

All prior production inputs remain enabled: aircraft photos and routes,
curated orbital and Starlink catalogs with `space-track`, marine supplement,
airport boards and object sharing. The application rollback predecessor is
`2930c1023b824f9b0c6df6908e177a36fa3a318f`, Worker
`99e075c7-a304-4923-a600-70fc6bd53578`, from deployment 41240006230.

Pre-release real Chrome acceptance covered phone portrait and short portrait,
short and wider landscape, coarse 1024x600/1280x720, and Tesla-like
1920x1080/1920x1200. Exposed controls remained at least 44px, with one details
scroller, one MapLibre canvas, no horizontal overflow and a hit-tested 120px
map square. A post-deployment Browser-canvas DOM read timed out twice, so the
release does not relabel HTTP smoke as another rendered-production check.

## Aircraft View from here (#625)

**Published on 2026-10-29 at about 23:09 UTC:** application
**`71721a0968e4699abbe0df4fb855bb6a73875e39`**, Worker
**`58f5fbfb-0511-4085-b2fe-9702d1a6d9e3`**, through successful
[deployment 40970928949](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/40970928949).
The deployment inputs were unchanged from #616. Feature PR #626 (source
`49b3f58`) and release PR #627 passed exact-SHA `validate`. The rollback
predecessor is application `184302b`, Worker
`2097a563-edd1-4743-b6e7-dd4baca745a5`. Auto-merge stayed armed on a CLEAN
release PR with satisfied rules, so the CLI merged it directly.

## Curated orbital recovery (#616)

**Published on 2026-10-28 at 23:39:09 UTC:** application
**`184302bba08856f565ce95ed891855379901bdea`**, Worker
**`2097a563-edd1-4743-b6e7-dd4baca745a5`**, through successful
[deployment 40788361250, attempt 2](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/40788361250/attempts/2).
Exact-main Validation 40788139171 passed. Checked #620/#621 and tree-neutral
#622 retain accepted tree `41c76124ec4568e568e383adeab1ae16ef309195`; complete
original protections/settings were immediately restored and deep-verified.
Attempt 1 failed before publication on Cloudflare internal error 10500.
The same unchanged owned run succeeded on retry, including protected-secret
cleanup and strict smoke.

**Native data actually recovered at 2026-10-29T01:17:29.965Z** through normal
admitted acquisition: schema 3, reference `curated-reference-2026-10-17-v2`,
460 complete records, digest
`d7c4a1b56f31736a6e865c44668172fae5bd3c1a4916c2183f456d6c52c08577`.
Native contract/reference/digest/freshness and all three famous targets pass.
No forced acquisition, partial publication, deadline reset or expiry extension
was used; Starlink/aggregate/compatibility smoke did not substitute for recovery.

Actual public Chrome 156 acceptance completed at 01:34:01 UTC: all three
aliases open canonical details and move the same map on Light 1280x900 desktop
and Dark 390x900 phone, with discovery also checked at 315x517. Real vector
features, one canvas, no horizontal overflow or observed runtime exceptions,
and zero catalog reads from typing/Go/reopening pass. Earlier enriched ISS
framing guards at 390x740/390x900 and independent #540 remain qualified;
this is neither a general phone-layout fix nor physical-device acceptance.

Every existing production feature/input/binding and secret/serialization/
source/physical/retry fence remains. Immediate predecessor: application
`74449d6b3a7928bc716c5283a3cb0f14b4f77056`, Worker
`d16771fa-0f73-47f6-abc0-cc6e72684b3b`. Receipt-only docs do not redeploy.
The [canonical receipt](https://github.com/vasilyevstan/LiveTrafficStan/blob/dev/docs/hosting-and-deployment.md#curated-orbital-recovery-616)
and [acceptance](https://github.com/vasilyevstan/LiveTrafficStan/blob/dev/docs/development-and-testing.md#curated-expiry-and-famous-satellite-aliases-616)
retain exact evidence and boundaries; [Find usage](Orbital-Tracking#find-aliases-and-curated-recovery-616)
explains aliases and expiry/recheck.

## Reviewed correctness corrections (#603)

**Published on 2026-10-27 at 12:41:17 UTC:** application
**`35eb4ebba103b015e87790b50e79d81d4ec28374`**, Worker
**`edbc296f-0737-4db8-acbb-ba4e77c1dd94`**, through successful serialized
[deployment 40505550090](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/40505550090).
Accepted #603, necessary zero-tree ancestry #608 and checked promotion #607
preserve tree `c0f7bbab6674015556116c7a0dd834ad9a218ea5`; exact-main
Validation 40505371703 passed. Complete original dev/main rules and repository
merge settings were immediately restored and deep-verified.

Publication, atomic-secret cleanup and the unchanged complete strict backup
smoke passed in Actions. The identical-input exact-source local build also
passed the same full strict smoke on `trackstan.xyz`. The enabled combined
shell is 3,760,390 bytes / 11 URLs and the deployment suite passes
214 files / 2,614 tests. Reuse qualified
[local native acceptance](Local-Development-and-Testing#correctness-regression-acceptance-603);
these HTTP checks do not claim another rendered/device matrix.

All existing production inputs, enabled sharing, D1/KV/coordinator identities,
main-only secrets and serialization/operation/source/physical/retry fences
remain. No migration, OCI operation or forced provider acquisition was needed.
The actual immediate rollback predecessor is application
`ed45f8d0da5ffca8965632fd19841fb3df0dcfec`, Worker
`611874b2-0cef-4e13-b40f-6585b971f644`. Later docs/Wiki commits do not redeploy
or replace the running application. The
[canonical receipt](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/hosting-and-deployment.md#reviewed-correctness-corrections-603)
records the same source, scope and evidence limits.

## Shared themes, light sky and contextual Find

**Published on 2026-10-27 at 12:16:21 UTC:** application
**`ed45f8d0da5ffca8965632fd19841fb3df0dcfec`**, Worker
**`611874b2-0cef-4e13-b40f-6585b971f644`**, through serialized
[deployment 40502264809](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/40502264809).
Feature #602, required zero-tree ancestry #605 and promotion #604 retain
accepted tree `71f50bfdb7de44ef93b3416fb44029c26e1e3188`. Exact-main
Validation **40502053587** passed. The sole temporary dev merge-method
addition was immediately restored; complete original dev/main rules and
repository settings were deep-verified, including persistent dev protection.

The deployment published successfully, but its immediate strict smoke failed
on a METAR release-header mismatch. **The Actions run remains failed.**
Later, the unchanged full strict smoke passed against both
`livetrafficstan.syntal.workers.dev` and `trackstan.xyz`, using a local build
with the identical production flags and verifying exact served bytes/release.
Both METAR origins then returned the expected SHA. No assertion relaxation,
cache purge, source change, rollback or duplicate deployment was performed.
The transient mismatch's precise edge/cache cause is not proven;
[#606](https://github.com/vasilyevstan/LiveTrafficStan/issues/606) records that
separate operational follow-up rather than claiming a green workflow.

Actual unmocked native Chrome 156 desktop acceptance verifies Find-first
reopening, a real current ISS contextual frame at zoom 2.511761, one real Dark
object-link creation and one resolution against saved Light, no preference
leak on a units change, effective-Dark Share view, and visible pale-blue native
globe/background. One retained canvas and zero observed runtime exceptions
pass. Local phone/captured-view evidence is reused, not relabeled as new
production/device proof. [Experience](Map-Navigation-Location-and-Themes#shared-themes-light-sky-and-contextual-find)
and [observer limits](Local-Development-and-Testing#shared-themes-light-sky-and-contextual-find)
retain legacy-link, visit-only and framing boundaries.

Preserved inputs are `artifact=application`,
`aircraft_delivery=oci-private-relay`, photos/routes/curated orbital/Starlink/
marine supplement/airport boards all `true`, and `orbital_source=space-track`.
Enabled sharing and existing D1/KV/coordinator identities, atomic main-only
secrets, serialization and operational/source/physical/retry fences remain.
No OCI operation, forced GP acquisition or airport-board Load was performed.
The compatible immediate predecessor is application
`e26e233877a53fe4332930e1e06ca47b1226260f` /
Worker `6d6e477f-8179-4360-81cb-084739166952`; a checked revert is also
compatible. No user-data reset or new rollback exercise is required.

## Cloudflared certificate-trust maintenance (#599)

**Completed on 2026-10-26 at 23:53:15 UTC:** the production OCI connector
was upgraded from confirmed installed/running `2026.9.3` to **`2026.10.4`**
after [Cloudflare's eMudhra advisory](https://blog.cloudflare.com/emudhra-certificate-compromise/).
The fixed Linux minimum is `2026.10.2`; this is not evidence of a breach.

An owned temporary replica reused the hardened unit and reached `/ready`
before the original was restarted. The original's actual running executable
then reported `2026.10.4` with `/ready` 200. The complete guest operation
exited 0; its temporary replica, unit and staged package were removed.
Preflight available memory was 250,364 KiB. Overlap does not guarantee that
all long-lived connections survive a restart.

The relay process/source `b54962f3cce89ea4757e4b47c829b895ebadc863`,
application `e26e233877a53fe4332930e1e06ca47b1226260f` and Worker
`6d6e477f-8179-4360-81cb-084739166952` remain unchanged. No application
deployment, token rewrite/export, admission reset, reboot or network change
was needed. One public aircraft probe at 23:54:13 UTC returned a successful
empty HTTP 200 result with exact application release, `no-store` and no CORS.

The installer/test now pin the actual `pkg.cloudflare.com` RPM checksum
`173965b09f7268b476a8e110dc68e02377f6622a10e19a3f16631bc8d6b4a6ee`,
which differs from the GitHub-built RPM. The host's RPM signing key was not
installed; the verified published checksum authenticated the downloaded bytes.
Do not disable TLS checks, rerun credential-writing bootstrap for a
package-only update, or treat application rollback as a connector patch.
The [canonical maintenance record](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/oci-aircraft-relay.md#certificate-trust-security-update-599)
and [#599](https://github.com/vasilyevstan/LiveTrafficStan/issues/599) retain
source delivery and full evidence. Other account tunnels are not inventoried
by this single-connector receipt.

## Necessary menu copy (#594)

**Published on2026-10-26 at00:54:32 UTC:** application
**`e26e233877a53fe4332930e1e06ca47b1226260f`**, Worker
**`6d6e477f-8179-4360-81cb-084739166952`**, through successful serialized
[deployment40251482931](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/40251482931).
Checked #596, the sole demonstrated zero-tree ancestry #598 and promotion #597
retain accepted tree`2301664555d058ede02d6f7e4cae3072b8deba8e`.
All seven owned Actions pass, including exact-main40251316868 and the
unchanged strict backup-origin smoke. The actual README/hosting receipt
conflicts are resolved without changing accepted bytes; complete original
dev/main rules and repository settings are immediately restored/deep-verified.

The user rejected #585's line-length-only result. Delete redundant toggle/
ready/success narration, duplicated headings/disclosures, ordinary globe/
ruler tutorials and orbital accounting rather than relocating them.
Keep controls, object facts, clocks, meaningful conditional errors, accessible
names and evidenced source/privacy/safety notices. Truthful online UNAVAILABLE,
context readiness/retry and chosen history retention replace misleading states.
No provider, scheduler, camera, lookup/matching, persistence or default changes.
Three directly coupled phone targets become44px; no layout redesign.

All eight local gates pass213 suites/2,566 tests. Two critics and one defender
are reconciled once; model/version identities were not exposed or invented.
Qualified111-scene local copy evidence, one67-scene corrective confirmation
and final in-scroller target/error checks remain distinct from production.
[Testing](Local-Development-and-Testing#necessary-menu-copy-594)
retains the closed-details observer error and other evidence limits.

Nine actual unmocked public menu cases finish at00:58:51.723 UTC in
Light1280x900 and Dark315x517. Exact served assets are
`index-pi-wVxll.js` /`index-yGZn463p.css`. Phone tasks have60.87% overlay,
178px bodies/160px useful content,44px primary actions and120x120 hit-tested
map space; Provider details measures51.67%. Native vector counts are813/
285, with one retained map/canvas and zero observed runtime exceptions.
Actual Center AX still says `Map focused: F Find, C Center.` with Settings
closed. Desktop controls retain their unchanged sizes.

The observer twice tried hidden desktop tab IDs on mobile; retain failures
and reuse all six completed cases, finishing only the three missing cases
through the actual phone controls on the same document. Final observed
network is one ordinary aircraft GET, with no lookup/share/board request in
that window; interrupted/disconnected periods are not reconstructed as zero.
Non-theme preferences match the actual Dark baseline at00:58:48, not an
invented cold-start record. Native mouse/emulated touch, transport/clock/
worker, DOM/React inspection, staged top scrolling and focus/device emulation
remain explicit. Reuse unchanged local/provider/PWA/sharing evidence, not a
new installed-update, physical-device/GPU/OS-popup or whole-app-health claim.
Independent #540/#554 and unrelated Wiki #595 remain outside this correction.

Every production input, enabled sharing/D1 identity, atomic main-only secret,
serialization and operational/source/physical/retry fence remains. No OCI
operation, forced GP or airport-board Load is performed. Compatible rollback
is application`05599569de5280082798835370fa66fe5489fc05` /
Worker`67209a87-2271-49e1-a444-d8b05fe76fa9`, or a checked revert; no user-data
migration/deletion. Wiki publication does not redeploy the application.
The [final Issue receipt](https://github.com/vasilyevstan/LiveTrafficStan/issues/594)
records verified canonical/Wiki publication and final disposition.
The following prior releases remain historical and rollback evidence.

## Default Relief and direct view links (#585/#587)

**Published on2026-10-25 at21:29:55 UTC:** application
**`05599569de5280082798835370fa66fe5489fc05`**, Worker
**`67209a87-2271-49e1-a444-d8b05fe76fa9`**, through successful serialized
[deployment40235668700](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/40235668700).
Checked #586/#588, necessary zero-tree #590 and promotion #589 retain complete
accepted tree`b7163b015d865c8a254848a01229b879ff926bd1`.
Exact-main40235575056 and unchanged strict backup-origin smoke pass.
The actual ancestry gate is BEHIND, not a content conflict; complete original
dev/main rules and repository settings are immediately restored/deep-verified.
All production inputs, enabled sharing/D1 identity, atomic main-only secrets,
serialization, persistent dev and operational/source/physical/retry fences
remain. No OCI operation, forced GP or board Load is performed.

Relief starts on, including reload/Reset; off lasts this session without a
saved field or geometric terrain. Menus retain short instructions, errors and
required source/privacy credits instead of repeated explanations. Captured
Share adds only an optional orbital `from-here` discriminator to existing
version-1 links; no route, schema, TTL/cap/statistics dimension, flag, provider,
dependency or replay camera is added.

Actual unmocked public STARLINK-1500/45744 acceptance completes at21:30:55 UTC.
One native create201 takes265.2ms; cached Copy creates none. Actual root302
and one native resolve200 in179.7ms automatically enter the exact current
Starlink-owned model; pre-Pause recipient time is3.644 seconds newer.
Saved ORBITS-off preferences stay byte-equal, incoming activation is
session-only, and native Returns retain valid satellite selection. Sender
Return restores the prior camera. Captured Dark315x517 geometry is59.35%,
160px useful body, hit-tested44px actions and120x120 map space. One canvas/
scroller, actual vectors/DEM and zero observed exceptions remain.

Four ordinary cache-only catalog reads are not forced GP acquisition.
Initial exact selection/camera are App-callback staged; subsequent controls,
transport, clock and worker are native. The ordinary wide-view selected-
satellite-plus-Layers state is69.75% with no qualifying120x120 region, not a
pass for independent #540/#554. Reuse local54-menu/14-sharing fixtures and
unchanged curated/provider/camera/PWA evidence; desktop/emulated touch/focus
is not physical-device/GPU, OS clipboard or native-hidden proof.
[Detailed evidence](Local-Development-and-Testing#default-relief-and-direct-view-links-585587)
retains those limits.

Compatible predecessor is application`cc3a4380c7f90ca8de4891bc4bd26e3674affcd1`,
Worker`8f35ac8c-4430-45da-862c-7692c68d3645`. Use existing checked rollback/
revert with the same D1 identity and inputs. Older strict clients may reject
marked links; ordinary REFRESH APP does not require clearing data. Later
receipt-only commits and Wiki publication do not redeploy the application.
The following earlier releases remain historical/rollback evidence.

## Unified compact Find (#578)

**Corrected presentation published on 2026-10-25 at11:06:55 UTC:**
application **`cc3a4380c7f90ca8de4891bc4bd26e3674affcd1`**, Worker
**`8f35ac8c-4430-45da-862c-7692c68d3645`**, through successful serialized
[deployment40187435971](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/40187435971).
Checked #582, the demonstrated zero-content ancestry #584 and promotion #583
retain frozen feature `36f2e205008f1f2beb069af7f6a343327e037792` and complete
accepted tree `1e6d1980440d6a8f59b6133ca5d8537f6d505957`.
All seven owned Actions succeed, including exact-main40187340943 and the
unchanged strict backup-origin smoke.

The user rejected the initial expanded LOKI result as too much text.
Plain flag/name/ID rows, inline View/Go/Locate and one source/age label replace
the metadata paragraphs, duplicate country lines and navigation prose.
Full attribution, semantic original-clock times/native provenance, errors,
busy actions and disabled reasons remain. Query/provider/navigation/state
behavior is unchanged; no new request, dependency, flag, binding or storage.

Promotion #583 actually reports DIRTY and a real merge finds nine conflicts.
Current main exactly equals pre-correction dev's tree; #584 preserves every
accepted byte. The existing guarded helper restores and deep-verifies complete
original dev/main rules and repository settings at11:02:23 UTC.
All current inputs, atomic main-only secrets, source/admission/physical/retry
fences, production serialization, persistent dev and disabled automatic
merged-branch deletion remain. No OCI operation or account/credential change.

Actual unmocked public acceptance completes at11:07:57 UTC for **LOKI /
367772280**: exactly one identity POST and one explicit Locate200.
The427-byte DTO preserves the original2026-10-24T22:07:41Z report and distinct
2026-10-25T11:07:56.069Z retrieval, full Open Waters credit and no metadata
clock. Dark315x517 and Light1280x900 show one85.36px result,44px Locate,
zero per-row paragraphs/disclosures and one short **Last report13hr ago**.
Phone query/row/action focus/preferences survive; the report projects onto
uncovered canvas at157.5x138.48px. Desktop retains the exact raw camera and
same mounted row/canvas; its content body is347.75px, not an expanded dossier.
Native transport/clock/worker,120/684 rendered vectors and zero exceptions
pass. No orbital request or automatic per-row Locate occurs. Ordinary eligible
traffic work remains permitted; this is not continuous whole-app availability.
Emulated touch/focus is not physical-device/GPU/OS-keyboard proof.

Reuse initial #578's genuine installed-update and unchanged provider evidence,
not another PWA/provider matrix. Local correction evidence is213 suites /
2,530 tests and the bounded native layout/Locate confirmation; source fixtures
are separate from that real public operation. No complete independent
#540/#554 map-space acceptance is claimed.

The **initial technical release**, application
`51c5439185bb27f0f3c4a31ca12240332312e1d7` /Worker
`4e51cd64-667c-4ff7-bcd0-9f5436d8c4ae`, was published at10:28:42 UTC through
successful40184845440 after checked #579/#581/#580. It removed the pickers,
but the later user feedback rejected its expanded prose; retain that evidence
as history and the compatible rollback, not final presentation acceptance.
Existing checked revert/version rollback requires no migration or new drill.
Wiki publication is separate from the running application; it does not
redeploy it. [Using Find](Map-Navigation-Location-and-Themes#one-find-explicit-online-search)
and [the final Issue receipt](https://github.com/vasilyevstan/LiveTrafficStan/issues/578)
retain exact identities, measured evidence and source/privacy limitations.

## Explicit outside-view ship Locate (#574)

**Published on 2026-10-24 at 22:10:48 UTC:** application
**`d91f5a460a0fd9e18a94c926ad119c1139c2b1c2`**, Worker
**`b05501e6-f281-47ff-9084-d88ad4517e1e`**, through successful serialized
[deployment 40137357306](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/40137357306).
Checked #575, necessary zero-tree ancestry #577 and promotion #576 retain
frozen feature `b32c378349cee817722bd1c26df01881897a9a58` and complete
accepted tree `1794b5440f26cfabf5bf71abbacdd55f77c4c5be`.
All seven owned Actions succeed, including exact-main40137268212 and the
unchanged strict backup-origin smoke. This is not continuous whole-app
availability or a new full primary-origin provider qualification.

The promotion's actual sole README ancestry conflict requires #577;
verified current main exactly equals the pre-feature dev tree. Zero accepted
bytes change. The sole dev merge-method addition is immediately restored,
with complete original dev/main rules and repository safeguards deep-equal
at22:05:50 UTC. All production inputs, atomic secrets, source/physical/retry
fences, persistent dev and disabled automatic branch deletion remain.

Actual unmocked public acceptance completes at22:11:45 UTC. One explicit
MMSI search and one Locate both return200 for **LOKI /367772280**. The427-byte
position DTO retains the original22:07:41 UTC observation and distinct
22:11:38.229 retrieval time, full Open Waters credit and no metadata clock.
Dark315x517 native emulated-touch Locate keeps query/list/button/focus and
byte-equal saved preferences; the273x44px action frames the report onto
uncovered canvas at157.5x138.48px, zoom9.788. One canvas,129 rendered vector
features, no overflow, native transport/clock/worker and zero exceptions pass.
Light1280x900 resize/theme retains camera, canvas and mounted result DOM,
not a second public Locate or a claim that the now-closed Find panel is
visible. Accepted local desktop/Light-Dark coverage is reused.
No orbital catalog request, board Load or automatic position lookup occurs;
ordinary eligible traffic reception is real and permitted. Emulation is not
physical-device/GPU/OS-keyboard proof. Reuse unchanged #563 installed-update
evidence; do not repeat an update matrix for unchanged PWA/state contracts.

Locate adds one explicit exact-MMSI newest-report operation to the existing
`/api/find/ships` POST, not a new service, binding, credential, dependency,
flag, cache or poller. Identity REST geometry is still discarded. Missing
reports/failures retain camera/context; actual original-clock reports may
commit ordinary safe navigation without inventing live traffic.

Preserve the checked exact-main serialized application workflow, every
enabled input including Space-Track, curated/Starlink, marine, boards,
photos/routes, sharing/D1 and private aircraft relay, atomic secrets and
all technical/source/physical/retry fences. Existing tabs use ordinary
REFRESH APP or normal reload; no preference/history clearing or PWA change.
The compatible predecessor remains application
`c5bfdac6098e15161e5e2b71eb06ef9c30b269e2`, Worker
`3141d3b2-a150-4984-bd58-734c30533097`. Existing checked revert/version
rollback needs no migration, new drill or source-state reset.

The [actual #574 receipt](https://github.com/vasilyevstan/LiveTrafficStan/issues/574)
records exact resulting application/Worker identities and bounded public
acceptance separately from
[26 accepted local fixture cases](Local-Development-and-Testing#explicit-outside-view-ship-locate-574)
and later documentation-only commits. Earlier releases below remain
historical qualification and rollback evidence.

## Soft Earth night shading (#570)

The client-only refinement removes the drawn outline and uses a soft,
linearly sampled local image. No production input, provider, secret, sharing/
D1 state, preference, installation identity or source/cadence fence changes.
Displayed-time/Pause and ordinary zoom-fade ownership remain.
**Published on 2026-10-24 at 14:19:24 UTC:** application
**`c5bfdac6098e15161e5e2b71eb06ef9c30b269e2`**, Worker
**`3141d3b2-a150-4984-bd58-734c30533097`**, through successful serialized
[deployment 40101869057](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/40101869057).
Checked #571, the sole demonstrated zero-tree ancestry #573 and promotion
#572 preserve complete accepted tree `29c0451aa9bad476aff11b1ffdcb0a2b8422f068`.
Exact-main Validation `40101759562` and the unchanged strict backup-origin
smoke pass; original safeguards are immediately restored/deep-verified.

Actual unmocked public acceptance at 14:20:28-14:20:36 UTC passes four inspected
Light 1280x900 / Dark 315x517 wide/captured images, with native capture, Pause,
theme, resize and Return. Current IRNSS 1B /39635 at about 35,830km provides
the high-eye scene; selection is staged through the actual App callback, not
claimed as another marker-pick test. Two ordinary cache-only catalog GETs
return 200; controls add none, with no sharing requests or board Load.
One native image/raster and canvas, real vectors, native transport/clock/
worker and zero runtime exceptions remain. Emulated touch is not physical-
device/GPU or optical proof; unchanged #563 update evidence is reused.

The [actual delivery receipt](https://github.com/vasilyevstan/LiveTrafficStan/issues/570)
records exact application/Worker identities and public acceptance separately
from documentation commits. The #563 application below is the compatible
historical predecessor, not the new runtime. Existing checked revert/version
rollback needs no migration, D1 change or orbital state reset.
[Canonical operations](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/hosting-and-deployment.md#soft-earth-night-shading-570)
and [scoped evidence](Local-Development-and-Testing#soft-earth-night-shading-570).

## Shared orbital entry and Earth context (#563)

**Historical predecessor, published on2026-10-24 at13:09:11 UTC:** application
**`74f67dd8d5e59233979def5328145963c6d5875a`**, Worker
**`9d982778-647d-44e8-92ee-dd76247c582b`**, through successful serialized
[deployment40096826810](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/40096826810).
#564, necessary zero-tree#566 and checked#565 retain frozen feature
`04e3be1d0bee50c71c4fdabcdd103edef5bffa16` / complete tree
`fd121ac4e881f1964c2812b4a9690fc7af7c6525`. All six required source/dev/
ancestry/promotion/main checks pass. The strict backup-origin smoke passes;
this is not continuous complete-provider-health evidence.

Original-dev CI passes before#565 reports actual DIRTY/CONFLICTING README/
testing-guide content. The existing guarded#566 merge retains every accepted
byte and immediately restores/deep-verifies complete original dev/main rules
and repository settings. All ten inputs, native Space-Track, atomic secrets,
serialization, persistent dev and physical/source/retry fences remain.
No D1 identity/schema/cap, secret, source-floor or preference migration changes.

Public native acceptance completes at13:14:36 UTC. Actual current
**SL-14 R/B / NORAD16882** creates one201 link from the header arrow;
cached Copy reuses it and the URL is selectable. One native200 recipient
resolve activates ORBITS for the session from saved-off preferences, leaving
those bytes unchanged and selecting the exact current model. Four ordinary
cache-only catalog200s span sender/recipient; controls add none.
Explicit desktop Return/phone X retain selection after worker resumption
and restore raw camera/handlers/FOV/pitch limit with zero error.

Light desktop is the actual1200x1216 native window at DPR1, not the observer's
nominal1280 screenshot filenames. Dark315x517 is emulated touch. Wide-Earth
imagery visibly has the quiet boundary; captured sources/time freeze with
Pause, but those images do not prove a visible terminator crossing.
Reuse accepted local visual coverage; do not force a boundary into every view.
One canvas/scroller,44px header controls and zero runtime exceptions pass.
Phone reads identify two controller refs, not all four;#554's full map-space
gate remains unaccepted. This is not physical-device/GPU/OS clipboard/
keyboard, spacecraft-lighting or optical proof.

The genuine retained controlled479a03b predecessor uses ordinary trusted
REFRESH APP to load new assets/time origin, retaining actual preference/
history-setting bytes, root scope/control, IndexedDB identity and history
epoch. Native writer revisions are not preference loss; no storage clearing,
fabricated old tab or repeated update is used. The initial sharing release
below remains historical compatible rollback/D1 evidence. Later canonical/
Wiki receipts do not redeploy the application.
[Canonical receipt](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/hosting-and-deployment.md#shared-orbital-entry-and-earth-context-563)
and [measured evidence](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/development-and-testing.md#public-follow-up-and-genuine-installed-update-2026-10-24)
retain exact source and qualifications. Roll back through the existing
checked application path, not D1 deletion or source-state reset.

## Exact object sharing (#553)

**Historical initial release, live since2026-10-24 at09:38:06 UTC.** Application
**`479a03b96a3a5a1847c40d781f0325edc60356c8`**, Worker
**`0f7ce603-d149-4476-a8f5-58df3f293f84`**, was published by successful
[deployment40082635395](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/40082635395).
Later canonical/Wiki documentation commits are not application deployments.

[#555](https://github.com/vasilyevstan/LiveTrafficStan/pull/555) and checked
[#556](https://github.com/vasilyevstan/LiveTrafficStan/pull/556) deliver main
`479a03b96a3a5a1847c40d781f0325edc60356c8` at 2026-10-24 01:18:40 UTC,
retaining frozen feature `e063ea5ef3c357ced8d937724f242b4218ed7da3` and complete
tree `329efb8ebc5310cb0456f3b66ea93928dba14c4f`. Feature/dev/promotion/main
Validation 40048643017 / 40048796850 / 40049116865 / 40049203607 all pass.

After the owner's access correction, protected
[setup40081713255](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/40081713255)
passes at09:23:13 UTC: actual Free subscription, shared-account reserve,
D1 identity/access and real production-SQL read/write/storage qualification.
Qualified `livetrafficstan-object-shares` UUID is
`e6d157a7-7c1f-43fa-a164-f0eb6e4c9fd3`; repository UUID/enable variables are
verified with no production-environment override. All ten existing deployment
inputs, native Space-Track, atomic secrets and technical safeguards remain.
No plan upgrade or additional deployment input is added.

Earlier subscription-read HTTP403 stops40049462583 /40081433610 are historical,
before resource writes; their exact denial cause was not established.
[#558](https://github.com/vasilyevstan/LiveTrafficStan/issues/558) is closed
after actual guarded qualification, not bypassed or called personal approval.
Do not rerun the workload against the live store merely to recover its summary.

Public native acceptance completes at10:11:03 UTC: three normal desktop
inspectors create201 links, cached Copy reuses them, and real root-token
GET/HEAD handoffs return uncached302. Each recipient document resolves once.
Aircraft/vessel exact current selection passes; the315x517 orbital recipient
retains ORBITS off, dated context and zero catalog requests. Saved points are
uncovered at useful framing, with one canvas, unchanged recipient preferences,
native transport/clock/worker and no runtime exception. Native resolve times
are174.4-394.6ms; the observer's three additional receipt resolves are separate
operations, not people. Three native Analytics POST204 payloads contain no
relevant short-link token; no custom sharing events/dashboard claim is added.

The genuine controlled461b56a predecessor uses trusted REFRESH APP in the same
tab to load479a03b/new assets while preserving actual preferences/history
settings, root control and history database identity. Normal history-writer
invalidation metadata changes are not preference loss. The original observer
failure remains; no fake predecessor, site-data clearing or source fix is used.
This does not establish physical devices/OS clipboard, historical row contents,
24-hour wall-clock expiry or continuous whole-provider health.

A pending-CI BEHIND status prompted tree-neutral
[#557](https://github.com/vasilyevstan/LiveTrafficStan/pull/557), but #556
actually auto-merged its original fb9d528 head before #557 merged at 01:20:31.
It was not unblocked by #557. Exact ancestry 40049229719 and resulting-dev
40049344895 pass, and original dev/main rules/settings are immediately restored
and deep-verified. **Wait for required checks and re-inspect actual blocking
status before creating ancestry repair**; transient BEHIND alone is insufficient.

One bounded D1 database and strict fixed APIs add 24-hour public identity links,
not a tracking/archive/backend platform. Source defaults are off; production
repository variables `OBJECT_SHARING_ENABLED=true` and the qualified
`OBJECT_SHARES_DATABASE_ID` avoid another dispatch input. For new activation,
after checked current-main promotion, fixed protected
`object-sharing-setup` must verify the actual Free subscription, seven complete
UTC usage days plus partial today, shared-account reserve, database slot/access
and actual capped SQL metering before enabling. Synthetic qualification must
stay below 100,000 reads, 10,000 writes and 10MiB. Local tests are not that evidence.

Use the existing serialized exact-current-main deployment, preserving private
aircraft, photos/routes, curated/Starlink, native Space-Track, marine supplement,
airport boards, atomic protected secrets and all physical/source/retry fences.
There is no separate disabled application deployment solely to run new checked
operations code. Real access/capacity failures are technical blockers, not a
request for personal approval or permission to broaden/extract credentials.

Public GitHub job summaries are not private despite protected dispatch.
The proposed sharing report was removed before publication; existing account
console fixed daily/top-10 queries keep 30-day aggregates private. Setup emits
only reserve-check results/synthetic measurements, not account usage or sharing
statistics. Native Web Analytics has no custom share events.

Disable sharing through the same checked deployment while retaining the D1 UUID
for independent bounded cleanup. Removing the binding or reverting to a
pre-feature Worker also stops cleanup; do not promise erasure or reset/restore
the database/counters. Expiry does not depend on deletion. No user-state
migration, source reset or new rollback framework is needed.
[Canonical setup/private queries/rollback](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/hosting-and-deployment.md#exact-object-sharing-operations),
[local evidence](Local-Development-and-Testing#exact-object-sharing-553)
and [actual activation/publication receipt](https://github.com/vasilyevstan/LiveTrafficStan/issues/553)
remain separate. Independent #554/#540, #545 and the redesign are untouched.

## Travel-aligned Earth-facing view (#549)

Historical compatible predecessor **`461b56ada8279372b35c01b3f787cd8142f5db4b`**, Worker
**`4c024bdc-caa7-4d1f-b2de-50630e5b89ad`**, publishes on
**2026-10-22 at20:21:42 UTC** through successful serialized deployment
[39847946680](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/39847946680).
Feature #550, the sole demonstrated strict-ancestry synchronization #552 and
checked dev-to-main #551 retain frozen source
`1db138e32ff8550d586d04d43382629463cbc8a6` and complete tree
`f85635eae868e318466a5091f00db1717fe64e94`. The resulting dev/promotion head is
`0bad8d110f0227b9804a3e742ed7a31a078812c0`. Feature/original-dev/promotion,
ancestry/updated-dev/updated-promotion and exact-main checks39845354063 /
39845623888 /39846355611 /39846945903 /39847319813 /39847326172 /
39847583046 all succeed.

The original promotion is MERGEABLE but BEHIND under the required strict
current-main check; there is no content conflict. #552 preserves the accepted
tree exactly while retaining released main ancestry. The existing guarded
merge immediately restores and deep-verifies complete original dev/main rules
and repository settings. No required CI, strict check, branch/deletion
protection or persistent dev safeguard is removed. Unchanged implementation,
reviews and accepted native cases are not repeated.

View from here now uses horizontal modeled Earth-relative travel as forward,
instead of fixed geographic north, while remaining Earth-facing. Nadir uses
travel as screen-up. Deliberate manual look offsets remain through motion;
missing direction is disclosed and holds neutral/last accepted reference.
Initial native-limit fallback changes pitch to nadir at the same azimuth,
not yaw by180degrees. This derives the existing SGP4 position/velocity without
another propagation, provider, endpoint, renderer, dependency or saved state.
All eight local gates pass204 suites /2,323 tests. Initial JS is587,941
Node-default-gzip bytes, +268 /0.0456%; CSS remains21,629 bytes.
Assets are`index-Dp-0UGNh.js` /`index-2ClVEzDt.css`, shell
`ca9f2c228d10a631ee68`.

All production choices remain: application, OCI-private aircraft relay,
photos/routes, curated/Starlink catalogs, Space-Track primary, marine supplement
and airport boards. Exact-current-main serialization, atomic protected secrets
and owner/source/physical/retry fences remain. The unchanged strict backup-origin
smoke passes. No relay operation, forced GP acquisition or airport-board Load
occurs; this is not a continuous whole-app/provider-health claim.

Actual native public acceptance at20:23:14 UTC independently qualifies high
BEIDOU5 /36828 in Light1280x900 and low STARLINK-5605 /55411 in Dark315x517.
Projected nadir screen-up and actual eye-to-target azimuth match modeled
forward; a6-degree manual offset survives2.5seconds of playback and Pause/Play.
Heading error is below0.001degrees, native eye/height residuals below0.000001m
and all raw Return errors are zero. Four identifiable controller references
and the navigation revision remain; one canvas/scroller,44px actions,
no overflow and120x120 map space pass. Phone overlay is38.82%.
Only two ordinary cache-only catalog GETs occur, both200; subsequent controls,
theme/layout and Return add none. Native fetch/WebSocket/clock/Worker remain.

The genuine controlled predecessor stays in the exact original tab through
trusted ordinary **REFRESH APP**: asset and document time origin change while
actual saved preferences, root scope/control and history database name/version
remain byte-equal. No site-data clearing, replacement tab or SW unregister is
used. This clean profile does not establish historical row contents. Public
observers and device/focus emulation are not physical-device/GPU/OS-keyboard
or optical proof; accepted local input/style/resize/lifecycle evidence is reused.

The [#549 receipt](https://github.com/vasilyevstan/LiveTrafficStan/issues/549)
records final canonical/Wiki verification separately from runtime. The #544
application/Worker below is the compatible rollback; no data migration or
new rollback drill is needed. Wiki publication does not deploy the application.
Independent #545/#540 and the redesign remain untouched.

## Focused Find and actionable navigation (#544)

Historical compatible predecessor **`4c470cf717fa4c838071e9b823bb742297aa52f2`**, Worker
**`1516e9d6-90f3-4df6-9377-f1a8fe4199ac`**, publishes on
**2026-10-21 at20:42:34 UTC** through successful deployment
[39672472089](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/39672472089).
Checked feature #546, the sole demonstrated tree-neutral ancestry correction
#548 and dev-to-main #547 retain accepted source
`d1652407bcf57d9081f20dc66925350cc2031fd3` and tree
`b1b22d071e3b82b7495c03cdb3d9960b411bf4f4`. The resulting dev/promotion head is
`b01b7f9ef4ae360ce570c36135bab68cbb565c1a`. Exact feature/original-dev,
ancestry/resulting-dev/promotion and main checks39670717284 /39671064946 /
39671458762 /39671744711 /39671752530 /39672211566 pass.
The actual release conflict, not a hypothetical ancestry concern, required
#548; complete original dev/main rules and repository merge/delete settings
were immediately restored and deep-verified. Unchanged source reviews and
accepted local cases are not repeated.

All nine production choices, serialized exact-current-main deployment, atomic
protected secrets and owner/source/physical/retry fences remain. The unchanged
strict backup-origin smoke passes. No relay operation, forced GP acquisition,
airport-board Load, Worker protocol, provider, dependency or persistence change.
Initial JS is587,673 Node-default-gzip bytes, +359 /0.0611%; CSS21,629 is +55.
Assets are`index-8zXhQkZc.js` /`index-2ClVEzDt.css`.

Find now presents one selected class/scope. Qualified satellite Go revalidates
the exact owner/current snapshot, navigates first, then opens matching details.
Phone Back restores the Find task/query/focus. Disabled Go explains absent
positions or old elements; newer source data for COSMOS is independently #545.
Current-view traffic, qualified aircraft last reports and explicitly
identity-only ship metadata retain their different contracts.

Actual native public acceptance at20:51:55-20:51:59 UTC passes Light1280x900
ISS25544 and Dark315x517 STARLINK-1090 /44968: real camera movement to the
authoritative committed target, exact-owner details, phone Back/query and close
focus. The actual COSMOS epoch is551.09hours old; the full22-day/14-day reason
and disabled44px Go are visibly readable and hit-testable. One canvas/scroller,
44px controls,16px input, native vectors and no overflow/runtime exceptions pass.
Only one ordinary cache-only GET per catalog occurs, both200; the remaining
theme/layout/navigation/query work adds none. No fixture or remote lookup.

The genuine controlled20:17 predecessor tab subsequently disappears from the
owned browser; preserve that connection failure. Ordinary navigation in the
same retained profile already receives current application assets, without
clearing site data. A genuine waiting worker then activates through trusted
**REFRESH APP**, changes document time origin and preserves byte-equal saved
preferences/history settings, root scope/controller and history DB name/version.
The application script changes on reopen, **not within that REFRESH**; no
uninterrupted-original-tab or historical-row-content claim. Reuse #535's
unchanged original-tab update evidence. Observer serialization/counter/splice
failures remain preserved; only pending observations are resumed.

See [the #544 receipt](https://github.com/vasilyevstan/LiveTrafficStan/issues/544)
for final public documentation/Wiki verification, distinct from runtime.
The #539 version below is the immediate compatible rollback; reverting this
small UI slice needs no user-data migration or additional rollback drill.
Browser emulation is not physical-device/GPU/OS-keyboard/native-select proof.
Independent #540 remains unfixed; Wiki publication does not deploy the app.

## Discoverable satellite search (#539)

Historical compatible predecessor **`73b426644cd29f75f5016efc49222026c8cff895`**, Worker
**`d8983827-3cd5-4283-a887-a1a7fd46ce0d`**, publishes on
**2026-10-21 at17:21:51 UTC** through successful deployment
[39642929106](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/39642929106).
Checked #541, the sole necessary tree-neutral #543 and promotion #542 retain
source`200973ad338bb0af6f967e733d4447f7435b06ff` and full accepted
tree`625d0879223609dd7339dfb4b821722deb5be699`. Exact feature/original-dev,
ancestry/resulting-dev, promotion and main Validation39640444313 /
39640728371 /39641940052 /39642294316 /39642304647 /39642682583 succeed.
The actual ancestry conflict is only the new hosting receipt versus its
absence in released squash history. The canonical guarded merge immediately
restores/deep-verifies complete original dev/main rules and repository
merge/delete settings; no source/native review is repeated.

All nine production choices remain: application, OCI-private aircraft relay,
photos/routes, curated/Starlink catalogs, Space-Track primary, marine
supplement and airport boards. Serialized exact-current-main deployment,
atomic secrets and owner/source/physical/retry fences remain. The unchanged
strict backup-origin smoke passes. No relay/provider operation, forced GP
acquisition, Worker protocol, dependency, data or persistence change.

Desktop **More -> Find -> Satellites, airports, ports & lookups** is now
promoted before unchanged traffic discovery and initially closed. Select
**Satellites / orbits** there or directly in phone Find. A local name/NORAD/
COSPAR draft is available before explicit Enable and stays through loading.
Coverage remains accepted curated records and the bounded512-record Starlink
sample, not all satellites. Initial JS is587,314 default-gzip bytes:
+23 /0.0039%, with unchanged CSS. Assets are`index-DvoAkyOy.js` /
`index-C1ktVLy5.css`.

Actual native public acceptance at17:28:25-17:28:31 UTC uses native
transport/clocks/workers, without fixtures. Light1280x900 and Dark315x517
pass visible labels/query, ISS25544/name/no-match/Clear, retained local
drafts, keyboard focus,44px actions, one canvas/scroller and no overflow.
Result identity and its enabled44px **Go to modeled point** are separately
scrolled into view and hit-tested, not merely found in DOM text. No navigation
is invoked. Only the two ordinary cache-only browser catalog GETs occur;
filter/class/theme/layout checks add zero requests and no airport quota.
The unchanged pre-existing #540 phone-map-space limitation remains explicitly
unpassed:315px overlay69.38%, no120x120 region. Desktop complete union is
24.97% with120x120 space. Local six-case/390px evidence is reused.

The genuine retained predecessor was **uncontrolled** on first install.
Its active worker has no waiting replacement and the unchanged app correctly
offers no REFRESH APP. Preserve the initial observer deadline failure;
one ordinary browser reload, without bypassing cache or clearing data,
changes asset/time origin and controller false -> true while retaining
byte-equal saved preferences, root scope and history database name/version.
This is not new waiting-worker/REFRESH APP acceptance; reuse #535's unchanged
controlled-update evidence. No historical-content, physical-device/GPU,
OS-keyboard or native-select-popup claim.

The [#539 receipt](https://github.com/vasilyevstan/LiveTrafficStan/issues/539)
records public canonical/Wiki verification separately from this runtime.
The compatible loaded-board-search version below remains the established
rollback, without migration or a new drill. Wiki does not deploy the app.

## Local search within a loaded board (#535)

Historical compatible predecessor **`85f1966cfd01a8fca84d6b6e4c8018fab6d98bc8`**, Worker
**`e43955f2-54cd-4332-817e-12dd59f16ed8`**, was published on
**2026-10-21 at07:38:27 UTC** by successful deployment
[39563252395](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/39563252395).
Feature #536, necessary tree-neutral #538 and checked promotion #537 retain
source`db28f128c04d1f68ca18a8c6fba473f09cfde7d4` and the complete accepted
tree`331bab7c77d38bcfb547635043e08bd36a03ffbb`. Exact feature/original-dev,
ancestry/resulting-dev, promotion and main Validation39561690944 /
39561949136 /39562572405 /39562828177 /39562836201 /39563063243 pass.
The actual conflict is only release-document ancestry. The guarded repair
preserves accepted bytes and immediately restores/deep-verifies complete
original dev/main rules and repository merge/delete settings.

All production inputs remain: application, OCI-private aircraft relay,
photos/routes, curated/Starlink catalogs, Space-Track primary, marine
supplement and airport boards. Serialized exact-current-main deployment,
atomic secrets and every source/physical/retry fence remain. The deployment's
unchanged strict backup-origin smoke passes. There is no App/map/provider/
controller/Worker/workflow/dependency/dataset or persistence change.

**Search loaded flights** is a local projection of reported flight numbers
and other-airport names/codes. Loaded totals/order/codeshares/statuses remain;
filtered zero means **No matching loaded flights**, not cancellation or
nonexistence. No additional endpoint, startup work, periodic work, request or
quota is introduced by filtering. Matched initial JS is587,291
Node-default-gzip bytes (+644 /0.110%), assets`index-DdkZMnr3.js` /
`index-C1ktVLy5.css`, shell`e28c9701fc42cc0641d5`.

Native public acceptance begins at07:40:51 UTC. The genuine predecessor tab
uses ordinary REFRESH APP: asset`index-TlqYvlfC.js` becomes
`index-DdkZMnr3.js`, document time origin changes, and byte-equal preferences,
controlled root scope and history database identity remain, not historical
contents. One existing explicit EETN GET returns200 and17 arrivals /
15 departures. Light1280x900 flight-number matching, no-match, loaded totals,
Clear/focus, direction retention,44px controls, one canvas, no overflow and
unchanged query-operation camera pass. Typing/Clear/directions add zero board
requests. Real numbers are transient; only aggregates and generic no-match
screenshots are retained.

The public phone search case is **not claimed complete**: at315x517 EETN
projects to x317.495 outside the315px canvas, consistent with the existing
viewport-based airport deselection rule. The original checker failure is
preserved; read-only geometry confirmation adds no board request. The six
accepted same-build native local Light/Dark desktop/phone cases provide the
positive phone evidence. No update or real Load is repeated to rescue a
test assumption. Native transport/clocks/workers remain; emulation is not
physical-device/GPU, OS-keyboard or physical airport-picking proof.

At07:49:05 UTC both origins anonymously return exact built HTML/SW/manifest/
JS/CSS bytes and invalid-board400 with the actual application release
header, using zero additional live-provider probes. This is distinct from
the deployment's strict backup smoke and is not an extra primary live smoke.
The [#535 receipt](https://github.com/vasilyevstan/LiveTrafficStan/issues/535)
records final public documentation/Wiki identities.

The orbital application/Worker below is the immediate compatible rollback
via the established checked path. No preference/history migration, relay
redeployment, forced GP acquisition or new rollback drill. Wiki publication
does not deploy the app; historical receipts remain historical.

## Orbital view refinements (#529)

Historical compatible predecessor **`18c76cf8cb0889e78c5a6352a935c4ad4c7cd5f6`**, Worker
**`5e417c69-a8cb-43e4-be9f-594b6b9e8254`**, was published on
**2026-10-21 at03:25:34 UTC** by successful deployment
[39538387248](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/39538387248).
Feature #530, required tree-neutral #531 and promotion #532 preserve accepted
source `0f51eb9453911b843976e2b80a97865d7affbf01` and application tree
`f7f12bba19f4562a68ddf293719eb9fd9f49dad3`. Exact feature/original-dev,
ancestry/resulting-dev, promotion and main Validation39537005249 /
39537458780 /39537726203 /39537907320 /39538010314 /39538234869 pass.
The sole real release-document ancestry conflict preserves exact accepted
bytes; complete original dev/main rules and repository settings are
immediately restored/deep-verified. Both unchanged strict origin smokes pass.
All incumbent production inputs, atomic secrets, serialization and
producer/source/physical/retry fences remain.

High Earth framing and native atmosphere preserve the actual eye and current
aspect; mouse-only inversion crosses nadir without changing touch/arrows or
ordinary map input. Eligible previous-area traffic can keep ordinary
reception, with bounded read-only low ground annotations and scoped reports
without high-view glyphs. This has real network cost, not global or
spacecraft-visible coverage. True-height peers failed native proof and are
omitted. Buildings retain source heights, not exaggerated geometry.
There is no dependency, renderer, physical worker, provider protocol,
endpoint, dataset, persistence or production-setting change.

Actual native public acceptance at03:26:44-03:32:03 UTC uses BEIDOU 5 /36828
in Light1280x900 and Dark315x517 plus STARLINK-34695 /64916 on the phone.
Inverted mouse, unchanged touch/arrows, native aspect/theme, moving modeled
eye, Pause/Play and exact raw/FOV/pitch/sky/handler Return pass.
Eye errors remain below0.081m horizontally and1m in height; raw errors are
zero. One canvas,44px actions,120x120 hit-tested map space and compact phone
overlay38.82-41.51% remain. The two identifiable traffic-controller refs
remain unchanged; the accepted local four-controller/cadence proof is reused.
No fixture, provider override, clock patch or geolocation is used.
Desktop emulation is not physical-phone/GPU, optical accuracy or exhaustive
supplemental-provider acceptance.

The genuine predecessor tab uses ordinary trusted REFRESH APP, changes
index-Bfz6FefH.js to index-TlqYvlfC.js and document time origin, and retains
byte-equal native preferences, controlled root scope and history database
identity, not historical contents. The first immediate after-Pause sample
fails; continuation waits native readiness/two frames and confirms the
existing held eye, completes its Return and only the remaining Starlink case.
The original failure and accepted update/input/aspect evidence are preserved,
without a product change or repeat deployment.

Required local gates pass203 suites /2,277 tests. Initial JS586,647
Node-default-gzip bytes is +1,355 /0.2315% against the585,292-byte whole-task
baseline, below1%. CSS, dependencies, provider sources and persisted schemas
remain unchanged.
The Find application/Worker below is the compatible predecessor; rollback
uses the existing checked path with unchanged inputs/atomic-secret safeguards,
not a migration or new drill. The
[#529 receipt](https://github.com/vasilyevstan/LiveTrafficStan/issues/529)
records later canonical/Wiki publication identities. Documentation does not
redeploy the accepted application; earlier receipts remain historical.

Canonical public receipts are published through #533/#534 at documentation-only
main `92f146e9cfc0132416f1542ef153965bc315ad07`, accepted tree
`93f2be63511fcf1049349d0ed8d5a0510f7533d1`. Exact receipt-head/dev/promotion/main
Validation39539679314 /39539856865 /39539931626 /39540102551 all pass.
The nine-page Wiki publication records the same running application above;
neither documentation publication causes another deployment.

## Static Find without markers (#526)

Historical compatible predecessor **`849a10b43286b581c70108fb3471d3679795e36f`**, Worker
**`f99e96e6-7e07-4908-943a-25f914444cd2`**, was published on
**2026-10-21 at 00:23:43 UTC** through successful deployment/smoke
[39520911141](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/39520911141).
Feature #527 and direct dev-to-main promotion #528 deliver source
`de953e91c55d68447fda6d60ea70f7a114b1c457`, dev
`7fc563b27e6e0b156f6435b1f6374e036b011206`, accepted tree
`0a6bef7bdcfeccb39fc44a90194bae04cce588ca`. Real merge-tree proof is clean;
no ancestry or protection change is introduced. Exact feature/dev/promotion
Validation 39519654103 / 39519865478 / 39520343740 and exact-main
[39520586168](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/39520586168)
pass. All incumbent production inputs, atomic secrets, serialization and
provider/physical/retry safeguards remain.

The genuine predecessor tab performs native ordinary REFRESH APP:
`index-C9v1KeKJ.js` becomes `index-Bfz6FefH.js`, document time origin changes,
and raw preferences, root SW scope and history database identity remain
equal. Actual public 315x517 native-touch Find loads both catalogs with
hidden/unpickable markers, navigates into full airport/port facts, restores
both drafts with Back, and deselects/focuses correctly with X. Full bodies
are 180px, one canvas, no horizontal overflow or unhandled runtime error.
There are no provider/clock/worker fixtures or geolocation. Controlled class
choice is not OS-popup keyboard acceptance; emulation is not physical-phone
performance or a historical-row-content proof.

One observer asserted focus before the existing animation-frame handoff.
Preserve that failure and the completed update/load/navigation evidence;
only the unfinished port Back/X/focus is confirmed with the frame awaited.
No product change, extra release or repeated whole acceptance was needed.
Public release headers identify the exact running source. This six-page
Wiki publication is documentation-only, not another deployment.

Main JS is 585,635 Node-default-gzip bytes: +343 / 0.0586%; CSS, workers,
dependencies and persisted schemas are unchanged. The immediate compatible
rollback is the historical application/Worker below via the existing
checked rollback path; no new migration or rollback drill is claimed.
The [#526 receipt](https://github.com/vasilyevstan/LiveTrafficStan/issues/526)
records publication identities and final anonymous verification.

## Ordinary top-down detail (#522)

Historical compatible predecessor **`147fb608c85c2ccd05ba306ab408fca4c4505baf`**, Worker
**`6c7b12ab-268a-456d-93ef-012e73f1dc0b`**, was published at
**2026-10-20 17:30:45 UTC** by successful
[39466517625](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/39466517625).
Checked #523, necessary tree-neutral ancestry #524 and promotion #525
deliver accepted feature `7ec11a6686abd6aff5eedeb1e3aebfba783a1e25`, tree
`46222330f0d56983cfed2148c49b74f0fb888dd0`. Feature/original-dev Validation
39464927818 /39465161823, ancestry/resulting-dev 39465600481 /39465881504,
promotion 39466045061 and exact-main
[39466233209](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/39466233209)
all pass. A real nine-file ancestry conflict required #524, not another
source review; the guarded merge immediately restored/deep-verified complete
dev/main rules and repository settings. Persistent dev remains protected.

All production inputs remain: application, OCI private aircraft relay,
photos/routes, both orbital catalogs, Space-Track primary, marine supplement
and airport boards. Exact-current-main serialization, atomic protected
secrets, source/physical/retry fences and provider floors remain unchanged.
The deployment's unchanged strict backup smoke and the one unchanged strict
primary smoke both pass. These are bounded release observations, not ongoing
uptime or a diagnosis of independent #500.

Actual native public acceptance begins at 17:31:50 UTC without fixtures or
transport/clock/worker replacement. The genuine predecessor tab performs
trusted ordinary REFRESH APP, changes asset and document time origin, and
retains byte-equal saved preferences, history database identity and the
controlled root scope. Light 1280x900 and Dark 315x517 show real existing
land-use/transport context on the same single canvas, without relief,
geometric terrain, overflow or unhandled runtime exceptions. Actual ferry/
station names are confirmed at zoom 13; this is not public aircraft-picking
proof. Local fixture picking and full production-CSP observation are separate.

The first Light image caught native label fading. Only settled Light zoom-13
and Dark phone zoom-11.5 captures are confirmed afterward; the accepted
update/source cases and original images remain. Dark phone detail in the
dense central-city zoom-13 crop is incremental, not a dramatic transformation
of every view. Actual tile content, rank, zoom and collisions still matter.
Desktop/emulated touch and explicit CDP focus/freeze are not physical-phone/
GPU, native-hidden, OS-focus or historical-row-content proof.

Assets: `index-C9v1KeKJ.js` /`index-CCuk1d2k.css`. Matched initial JS is
585,292 Node-default-gzip bytes, +683 /0.1168%. Existing glyph ranges can add
about 24 kB in two matched Light cases; geographic tile URLs do not increase
in that comparison. There is no new dependency, renderer, data source,
controller, camera mechanism or persistence. No RELIEF switch or tilt is
needed for this ordinary-map refinement.

Use [navigation](Map-Navigation-Location-and-Themes#ordinary-top-down-detail-522),
[source bounds](Data-Providers-Licensing-and-Attribution#ordinary-vector-city-detail-522)
and [local evidence](Local-Development-and-Testing#ordinary-top-down-detail-522).
Six related canonical pages are already in the checked application tree;
this nine-page Wiki publication does not redeploy the application.
The [#522 receipt](https://github.com/vasilyevstan/LiveTrafficStan/issues/522)
records final publication identities and anonymous byte/link verification.
The compatible immediate rollback is the historical #518 application/Worker
below, or a checked revert; no saved-data migration or new drill is required.

## Lightweight map detail (#518)

Historical compatible predecessor application **`f1a8722547a95bcb3423519a357cd8209ec7140e`**, Worker
**`8ae97c38-905a-4d0f-a711-ca7ee17ac954`**, was published at
**2026-10-19 21:56:07 UTC** by successful
[39331137620](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/39331137620).
#519, demonstrated zero-tree ancestry #521 and checked #520 deliver the
accepted source `72ba249843c36c50a653e21ee2e4fdc073e2471b`, tree
`1c80d6dc95387253efcf3344d4b32d90039f8fdc`, without changing accepted bytes.
Feature/original-dev/ancestry Validation 39328886338 /39329301379 /39330295144,
resulting dev/promotion 39330524754 /39330531039 and exact-main 39330920198
all pass. The canonical guarded ancestry merge immediately restored/deep-
verified complete original dev/main rules and repository merge/delete
settings; strict checks, main protection and persistent dev remained intact.

All production inputs remain: application, OCI private aircraft relay,
photos/routes, both orbital catalogs, Space-Track primary, marine supplement
and airport boards. Protected atomic secrets, coordinator/source/physical
fences and provider floors remain unchanged. The deployment's strict backup
smoke passes, as does the unchanged strict primary follow-up. These are
bounded observations, not a continuing-uptime guarantee or a diagnosis of
historical aircraft #500.

Actual public acceptance at 21:57:56-21:59:53 UTC uses native transport, clock
and workers, no fixtures, in Light 1280x900 and Dark 315x517. Real Alpine
hillshade and Tallinn building scenes render 43/29 queried extrusion features,
five installed land-cover classes, 158.5x44 /134x44 native mouse/emulated-touch
RELIEF actions, one same canvas and no horizontal overflow. Actual S3 tile
responses pass under deployed CSP, with no physical terrain, camera change
from toggling, startup/reload DEM work or unhandled runtime exceptions.
The original old tab/profile performs trusted ordinary REFRESH APP and
actually reloads: asset/time origin change, byte-equal saved preferences,
history database identity and controlled root scope remain.

Initial installation activated without controlling its first page; ordinary
navigation established the accepted baseline. Native hidden parking was not
proved, so that exact owned page was explicitly frozen until release, then
resumed. The first theme-action observer did not await disclosure/focus;
the accepted update was retained and only pending scene cases completed
with explicit CDP focus. All failures remain recorded, not treated as app
patches. This is not physical-phone/GPU/OS-focus/hidden or historical-row
content proof. Local renderer/integrated fixture evidence remains separate
in [Testing](Local-Development-and-Testing#lightweight-map-detail-518).

Assets: `index-C39mnWnT.js` /`index-CCuk1d2k.css`, shell
`4760e2c7d2ed2b443498`. Matched initial JS is 584,609 Node-default-gzip bytes,
+1,866 /0.3202%; no dependency, renderer, backend, worker, provider scheduler
or persistent field is added. Relief stays session-only and off on reload.
The expensive fine-relief trial was rejected rather than hidden in startup.

Use [map navigation](Map-Navigation-Location-and-Themes#richer-map-detail-518)
and [source/privacy/rights](Data-Providers-Licensing-and-Attribution#optional-land-relief-518).
Canonical README and six directly related guides travel in the checked
application tree; this Wiki publication does not redeploy the Worker.
The [#518 receipt](https://github.com/vasilyevstan/LiveTrafficStan/issues/518)
holds final public-byte verification/publication identities. Simple rollback
is the compatible predecessor immediately below, or a checked feature revert;
no stored-data migration or new rollback drill is required.

## Moving 3D orbital view, 2026-10-19

Historical compatible predecessor application **`d5d38b3a4a696f87cc2ef5c4c1c1a1f56d8d8325`**,
Worker **`9808dd9b-4d78-4a72-aa60-c34ff757f059`**, was published at
**19:50:49 UTC** by successful
[39314191422](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/39314191422).
#515, demonstrated zero-tree ancestry #517 and checked #516 deliver #514.
Accepted feature is `e68db7db378898777612208553bab24ca06d4c00`, tree
`2d475f1ee7352350db6dfe2fba10eee1ea42e22d`, unchanged through release.
Exact feature/original-dev/ancestry CI 39312278279 /39313008334 /39313435556,
resulting dev/promotion 39313770604 /39313778519 and exact-main 39314004244
all pass. The sole dev merge-method exception was immediately restored and
complete dev/main rules and repository settings were deep-verified.
No check was disabled, main rule changed or persistent dev deleted.

All production inputs remain: application, OCI private aircraft relay,
photos/routes, both orbital catalogs, Space-Track primary, marine supplement
and airport boards. Atomic protected secrets/cleanup, original coordinator
identities, authority/retry/source clocks and physical fences remain.
Unchanged strict backup and primary origin smokes both pass. This bounded
observation neither guarantees uptime nor diagnoses historical aircraft #500.

Native public acceptance at 19:51:53-19:53:37 UTC, without fixtures or
transport/clock replacement, selects actual **COSMOS 1743 /16719** in Light
1280x900 and **STARLINK-2428 /48099** in Dark 315x517. Curved-horizon motion
measures 29.88px /16.21px over four wall-clock seconds; native mouse/emulated
touch/arrows, Pause/Play, exact full raw Return/eight handlers/native maximum,
one canvas, 44px actions, 120x120 map clearance and no overflow/exceptions pass.
Paused displayed time/eye/frames stay unchanged; Play advances current model.
No catalog request occurs during the measured moving intervals. Actual
screenshots show incumbent regional vector cartography, not synthetic scenery.

The original staged predecessor tab/profile really loads the new asset by
trusted ordinary REFRESH APP, proven by changed native document time origin.
Saved preference bytes, history database identity and controlled root scope
remain equal. No storage clearing, SW unregistration or synthetic history.
This clean-profile check is not historical-content, physical-device/GPU,
OS-keyboard, optical or SGP4-accuracy proof; Chrome 155 uses desktop/touch
emulation with OS occlusion throttling disabled.
The DOM-serialization and desktop-summary-on-mobile observer failures remain
preserved. Accepted installed-update/desktop evidence was reused and only the
unfinished phone case completed; no application patch/redeployment followed.
Page-session network observation does not establish dedicated-worker tile
transfer bytes; an empty tile array is not zero basemap cost.

Assets: `index--m9tDhcb.js` /`index-CjxiLX1e.css`, shell
`ba9524da22eea484e75a`. Use ORBITS (Layers on phones), select a modeled
object, Details, View from here in Auto. Reduced motion starts paused;
Play is explicit. A geostationary object may genuinely be nearly still.
The existing previous-version rollback is the historical #510 application/
Worker below; no drill, source-state reset or data migration was added.
[Canonical boundary](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/hosting-and-deployment.md#moving-3d-orbital-release-boundary-514)
and [final receipt](https://github.com/vasilyevstan/LiveTrafficStan/issues/514)
distinguish runtime, source and documentation publication.

## Captured orbital view, 2026-10-19

Historical captured-only release/rollback predecessor; current runtime is above.

Application **`c4fb12b84cdc63091343ff936aaf5262ece8fc8c`**,
Worker **`103ccb4a-2354-4c8c-8b03-9536c2db9fca`**, was published at
**16:44:47 UTC** by
[39287736584](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/39287736584).
#509, necessary zero-tree #511 and checked #510 deliver accepted #508.
Exact ancestry, dev/promotion and main CI pass; main Validation is
**39286722145**. GitHub's documented Actions incident delayed availability,
not personal approval. The sole temporary dev merge-method addition was
immediately restored/deep-verified; main rules and repository settings stayed
unchanged, and persistent dev remains.

All current production inputs are preserved: application, OCI private
aircraft relay, photos, routes, both orbital catalogs, Space-Track source,
marine supplementation and airport boards. Atomic protected secrets,
coordinator/KV identities, acquisition/retry clocks and physical/source fences
remain. Secrets cleanup and unchanged strict backup/primary smokes pass.
This is a bounded current observation, not an uptime guarantee or a diagnosis
of historical aircraft outage #500.

Real native-source ATLAS CENTAUR 2 R/B /694 on Light desktop and
STARLINK-1274 /45387 on Dark short phone pass visible entry, fixed-eye native
input, exact raw Return/handlers, 44px Return, 120x120 map clearance and one
canvas. There is no fixture transport or forced GP acquisition.
The original profile retains saved preferences, history DB identity and root
SW; trusted REFRESH APP activates the waiting shell and genuinely reloads.
The original tab disappeared during the platform wait, so uninterrupted-tab,
historical-content, physical-device/OS-keyboard and optical/SGP4 accuracy
claims are excluded. [Full evidence](Local-Development-and-Testing#captured-orbital-view-508)
preserves observer failures separately from app behavior.

Assets: `index-CoXsQ8Mp.js` /`index-EDYXpE4j.css`, shell
`66cd2391583bbffad6b3`. Use ORBITS (Layers on phones), select a modeled
object, expand Details and choose View from here in Auto. Return restores
the previous map; this is not live follow or spacecraft imagery.
The prior accepted #507 application is
`e61968999d8021ee1790700d32f68bcda17e12b9`, Worker
`5bfa1ae5-6e09-4272-8ac1-3025e924a0df`, available through the existing
protected previous-version rollback. No new drill, data migration, provider
reset or relay change occurred. Later docs-only commits do not change the
running application; earlier dated receipts remain historical/rollback evidence.
[Canonical production receipt](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/hosting-and-deployment.md#captured-orbital-view-production-receipt-2026-10-19).

## Native orbital primary, 2026-10-17

Historical first native-primary deployment; the current runtime is above.

Running application **`1352c6e586366084b09bcb9cefa2a5cf5f9c8065`**, Worker
**`c207eeee-e817-4a9f-bbc7-49daaab85504`**, was published at 14:36:50 UTC by
[39041403972](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/39041403972)
after checked #497/#499/#498 and exact-main Validation **39040992159**.
Space-Track is the production primary and checked deployment default.
Checked #501, required tree-neutral #503 and promotion #502 publish the later
default/receipt main **`850ac936bdff54b07b3366d6846ebb2cabea890c`**; exact-main
Validation **39052950041** passed. The accepted tree stayed
`1582c3ea6ee807ba55aae476d06bb4ac87c86443`, and the sole temporary dev
merge-method addition was immediately restored and fully verified.
These later workflow/documentation commits did not redeploy or replace the
running application above; main protections and repository settings stayed
unchanged.

Ordinary native acquisitions published 512 records from 11,150 validated
Starlink rows at **14:47:30.799 UTC**, digest
`25859060d65b1d5eca08d60132559e8dbabea6ccf97bd56c08d399cd1f2b8fd8`,
and all 461 curated members at **16:47:29.803 UTC**, digest
`20fb29c3839839f8dd894aba089c93c39f3484bfda0f5adf2c7acf5e8bc8c398`.
A single bounded cache-only observer completed strict complete native and
matching-origin checks at 16:48:30 UTC. Actual desktop mouse/narrow emulated
touch selected EGS (AJISAI) /16908 and STARLINK-5535 /56356 with correct
source/type/caveats on one map and no incidental catalog read.

The independent qualifier is disabled; original DO identity, SQL rows,
two-hour parent/twelve-hour actual-Starlink clocks, physical/source/retry
fences and hard expiry remain. All previous production features and atomic
secrets remain; OCI relay source stays `b54962f3cce89ea4757e4b47c829b895ebadc863`.
No forced GP, new resource, paid service or OCI change occurred.

The deployment Action remains **failed** on aircraft 504; both exact-static-
matched full-origin follow-ups encountered the same independent outage #500.
No healthy-whole-app claim, relaxed smoke or unchanged redeployment follows.
The [canonical receipt](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/hosting-and-deployment.md#native-orbital-primary-production-acceptance-2026-10-17)
retains source digests, observer failures, rollback and browser evidence limits.
Explicit legacy rollback retains fences and can remain unavailable while
CelesTrak is unreachable; no new rollback drill is claimed.

<a id="current-production-local-map-tools"></a>

## Previous production: local map tools and squawk validation

#475/#476/#477/#478 and checked #479 publish application
**`306bb692b812c194d332bed2b190367e931f17a6`**, Worker
**`4255f6bc-6bc4-46e8-a0be-72fddb9805a6`**, through serialized
[deployment 38871737916](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/38871737916)
at **2026-10-16 08:09:52Z**. Exact promotion/main Validation
38871401504 /38871581875 passed. No ancestry repair, protection/merge
exception or eligible pending environment approval was needed.

Publication succeeded, but its immediate smoke rejected an orbital response
with a different release SHA. The Action remains failed; both later unchanged
full strict-origin smokes passed. No redeploy, relaxed assertion, provider
override or infrastructure change followed. The specific transient mismatch
mechanism was not established.

JS/CSS are `index-DNAs5cZj.js` /`index-D8ShBdFB.css`, shell
`805094e97765618b154a`. Every prior enabled deployment input, atomic secret,
current-main/ownership/serialization fence remains. The immutable OCI relay
is unchanged at **`b54962f3cce89ea4757e4b47c829b895ebadc863`**; this
browser/domain-only release did not require another relay activation.

Genuine ordinary **REFRESH APP** at 08:14:57-08:15:00Z preserves exact raw
native-saved preferences, root SW/controller and history database identity,
not observation-content proof. Seven production native checks plus a narrow
non-Home C confirmation pass the changed desktop/short-phone Light/Dark
behavior on one real vector map. Required local gates pass 197 suites /
2,022 tests. [Testing](Local-Development-and-Testing#local-map-tools-and-squawk-acceptance-470-473)
preserves numeric measurements, partial-provider snapshot and browser limits.

Compatible rollback is predecessor application/relay
`b54962f3cce89ea4757e4b47c829b895ebadc863`, Worker
`0b4841f3-8321-4c7e-9567-72f47dd6bf57`, using the existing serialized
workflow and all enabled inputs. No migration, extra rollback drill or
documentation redeployment. Later documentation commits are not runtime.
See the [canonical receipt](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/hosting-and-deployment.md#local-map-tools-production-acceptance-2026-10-16).

Canonical #480/#481 publishes documentation-only main
**`e26eb4050bf17a671830ed0800c1cf304364d9d4`**; exact-main Validation
**38874498176** passed. The two actual README/testing squash-history
conflicts required tree-neutral #482, preserving the accepted full tree
`7efa9862e1fe3ae29ba55ca7fd55df3b9194af84`. Its sole dev merge-method
exception was restored at **08:31:59.100Z** and deep-verified; main rules and
repository merge/delete settings stayed unchanged. Exact head/dev/ancestry/
final-dev/promotion checks passed without another source review or UI batch.
All three canonical files are anonymously byte-verified. This did not
redeploy application `306bb692`.

<a id="current-production-mobile-workspace-and-search-449"></a>

## Historical production: mobile workspace and search (#449)

#465, required tree-neutral #467 and checked dev-to-main #466 publish
application **`b54962f3cce89ea4757e4b47c829b895ebadc863`**, Worker
**`0b4841f3-8321-4c7e-9567-72f47dd6bf57`**, through
[serialized deployment 38663282368](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/38663282368)
at **2026-10-15 01:02:12Z**. Exact feature/main Validation
38661874237 /38662956655 and both strict origin smokes pass.
All private-aircraft/photos/routes/curated/Starlink/marine/airport-board inputs,
atomic secrets, production serialization and current-main fences remain.
The owned gate inspection found no eligible pending environment approval.

The actual documentation-history conflict was resolved with an exactly
accepted tree, not a source redesign. The sole dev merge-method exception
was immediately restored/deep-verified; main protections and disabled merged
branch deletion remained. No unchanged-source review was repeated.

The exact-main immutable OCI relay was activated first through the existing
Run Command/deploy-release path, guarding prior
`18082a1e78d5bb9b0c2565f1fe82ae675e1cc9a8`. Relay/server/unit/script
checksums and exact health pass, both services are active, admission bytes
are unchanged and the maintenance timer is disabled/inactive. Two startup
connection-refused checks precede successful exact health, not rollback.
No credential extraction, provider request, identity rotation, admission reset
or new resource was part of physical activation.

JS/CSS are `index-DZq1uJMn.js` /`index-BrInOiYK.css`.
Native ordinary **REFRESH APP** at 01:03:33-01:03:37Z upgrades genuine
predecessor JavaScript, retaining raw native-saved preferences, root SW
scope/controller and history database name/version 2. Clean-profile
database identity is not historical-observation-content proof.
Required local gates pass **190 suites /1,863 tests**; seven real production
cases pass with native input/clocks/transport and no fixture/interception.
315x517 selected/task union is 61.24%, useful body 160px, with a 120x120
hit-tested free map region. Identity-only ships and the sole qualified
aircraft POST/navigation are accepted. Two total ship POSTs include one
preserved observer wrong-class attempt, not a second intentional proof.
Physical-phone/OS-keyboard limits and failed observers stay explicit in
[Testing](Local-Development-and-Testing#mobile-workspace-and-scoped-search-449).

Compatible rollback is application
`40486a29b5e15ea3be6c0b9fd06180cd68743e2f`, Worker
`24cfe6e4-7b15-4f04-a051-6bfe585ca6d7`, through the existing serialized
workflow without resetting admission/user state. The extended relay is
point-compatible. No unnecessary rollback drill or documentation redeploy.
Later documentation commits/Wiki are not the running app; #449 records final
anonymous byte verification. See the
[canonical runtime receipt](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/hosting-and-deployment.md#mobile-workspace-and-lookup-production-acceptance-2026-10-15).

<a id="current-production-orbital-recovery-454"></a>

## Historical production: fresh orbital and Starlink recovery (#454/#457)

#460, required tree-neutral #461 and checked release #462 deploy source
**`40486a29b5e15ea3be6c0b9fd06180cd68743e2f`**, Worker
**`24cfe6e4-7b15-4f04-a051-6bfe585ca6d7`**, through
[38521086886](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/38521086886).
Exact release/main CI 38520644510 /38520823579 and both strict origin smokes
passed, preserving every production input, atomic secrets and protections.
JS is `index-81BCBiGX.js`, CSS remains `index-BQuWWmR1.css`, shell
`e6d6eb3c98d628f725b8`. Later receipt-only commits do not redeploy this source.

Canonical receipts #463/#464 publish documentation-only main
`8a69c47d0f2924f1ec86eb7a5a929ac7331093fd`; exact-main Validation
38523872700 passed, as did exact head/dev/promotion 38523405486 /
38523626033 /38523716839. All five canonical files anonymously byte-match
the accepted tree. This later documentation SHA is not the running app.

The normal October 14 06:17Z event consumed the reviewed, exact-stop,
single-use amendment in the same producer. Status became `idle`, recovery
`verified`. Full public validators at 06:19:46Z separately prove KV publication:

| Catalog | Complete records | Retrieval/publication UTC | Canonical digest |
| --- | --- | --- | --- |
| Curated schema 2 | 461 | Retrieved `06:17:20.153Z`; published `06:17:25.469Z` | `c717cf0b0d96d53a3287e168ddf623b2d8cfc5996e0df005a6d18b1c0e47ea08` |
| Starlink schema 2 | 512 from 11,100 paired rows | GP `06:17:26.625Z`; SATCAT/publication `06:17:27.136Z` | `cb691da325518118722027e226608e43692c8312a12fe95ba17ddf3572e12e39` |

Preserved shared/actual-Starlink deadlines are 08:17:20.153Z /18:17:25.469Z
on October 14, not guaranteed event times. Never force work because a Cron
arrives before a strict deadline. Another denial reblocks; an inconclusive
result retains the main active-attempt fence, including under older rollback
readers. Redeployment cannot replenish authorization.

Required gates passed **181 suites /1,713 tests** and existing data/build/
dry-run checks. Six real production Light/Dark layouts retained one canvas
through themes/resize and no horizontal overflow/runtime exceptions. Native
map clicks selected **STARLINK-4109 /53268** and post-update **CZ-2D R/B /28738**
against the exact new snapshots. One read per catalog in the initial batch;
zero additional catalog reads in the curated follow-up. No interception,
fixtures, changed clocks or direct CelesTrak browser requests.

Ordinary reload had already loaded the new JavaScript before genuine
**REFRESH APP** retained current raw preferences, root scope and database
names. The new document legitimately replaces its map; this clean profile
does not prove old historical-content retention. Failed projected-hit and
old-document observer assumptions are preserved in
[Testing](Local-Development-and-Testing#orbital-recovery-and-fresh-production-acceptance-454457).
No physical-phone/full mobile-usability or permanent-source-availability
claim is made by that orbital milestone. #449's later mobile acceptance is
recorded above.

The earlier HTTP403 reason remains unknown. Current policy review and normal
successful access did not require a replacement, reset, identity rotation,
expiry extension, credential change or forced acquisition. The full
[canonical receipt](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/hosting-and-deployment.md#orbital-source-recovery-and-fresh-production-acceptance-2026-10-14)
preserves prior failures and rollback evidence.

<a id="current-production-orbital-diagnostics-454"></a>

## Historical production: orbital diagnostics, upstream acquisition blocked (#454)

#455/#456 deploy source **`7c188f184bdcb43c7016e46c2ae7a4f8e527f8ee`**,
Worker **`0603e051-d438-4fa6-a5c0-25de8f09177d`**, through serialized
[38443144710](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/38443144710).
Exact head/dev/release/main checks and both origin smokes passed with every
existing production input and safeguard retained. Client JS/CSS and shell
remain identical to the analytics predecessor.

Actual producer status at `2026-10-13T18:06:03Z` is **blocked/HTTP403** with
the maximum-safe-integer fence; shared start `2026-10-12T14:17:53.618Z`,
Starlink `14:17:58.562Z`. Existing catalog GETs now read bounded scalar state
through the same actor's private GET, never reserving or resetting acquisition.
Both held catalogs are over 24 hours old; C/S UNAVAILABLE is truthful.

Whole-app checks pass **181 suites /1,678 tests**, all existing data/build
checks and real desktop/mobile core-map/traffic/theme/fullscreen/discovery
checks. [#457](https://github.com/vasilyevstan/LiveTrafficStan/issues/457)
records the actual external access/source-contract dependency. No fresh
satellite/selection, physical-phone, full gesture or WCAG acceptance is claimed.
Do not bypass provider stop, expiry or clocks. The earlier analytics receipts
below remain historical and their collection acceptance is unchanged.

<a id="current-production-analytics-bootstrap-440"></a>

## Historical production: analytics collection accepted (#440)

#446/#447 deliver application
**`4307ae00359aa450db0aaabc2eb39dca408d3e1b`**, Worker
**`22db54e1-5a7e-459b-b051-025a3cfc1cdc`**, at
**2026-10-11T20:13:51Z**. Accepted application tree:
`32145140f84d48e867548e5fd51ccbe7ee984d36`; JS `index-BHPYO_IB.js`,
CSS `index-BQuWWmR1.css`, shell `127ee680f9aa937d06b3`
(11 URLs /3,596,132 bytes).

Required accepted gates passed 181 suites/1,672 tests. Feature/dev/release/
main checks 38169891824 /38170568727 /38170627664 /38170813939 passed.
[Serialized deployment 38171231016](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/38171231016)
and both strict origin smokes passed. OCI private-aircraft, photos, routes,
curated/Starlink catalogs, marine supplement and airport boards remain
enabled; atomic credentials/serialization/current-main fences are unchanged.
No provider, map, install/history schema or camera lifecycle changed.

The real hosted beacon's local blocked-before-transmission acceptance proves
opaque selected-object INP, one page/map/script and no private sentinels.
Ordinary production REFRESH APP loaded the new shell and retained genuine
prior history/consent/root identity, with mixed-observer preference and
active-row qualifications in [Testing](Local-Development-and-Testing#visitor-analytics-440).
Root/index keep no-transform; primary has one manual beacon, backup none.

[Read-only account statistics 38171783640](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/38171783640)
returned **5 views /5 visits, sampling interval 1**, for exact trackstan.xyz
in `2026-10-10T20:20:30.164Z` through `2026-10-11T20:20:30.164Z`.
Live schema/access and real dashboard-backed data are proven, not a UI login,
unique people or every populated dimension.

**Fresh manual collection is accepted as of 2026-10-13.** Following authorized
Manage site setup, the same-token native official POST returned **204** at
`05:37:38Z`, with correct allow-origin and CF-Ray `a49bfe576c221b5d-WAW`.
One map/script and `spa:false` remained; no collector error, app/token/
credential change or redeployment.
[Read 38352457075](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/38352457075)
confirmed `autoInstall:false`, zero writes and complete zero totals.
[Delayed read 38352961950](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/38352961950)
returned **one view / one visit, sample interval 1**, for exact trackstan.xyz
in `2026-10-12T05:44:53.019Z` through `2026-10-13T05:44:53.019Z`.
These are new received data after aggregation, not a unique-person count
or per-event attribution among other visits.
Detailed [#448](https://github.com/vasilyevstan/LiveTrafficStan/issues/448)
preserves the initial 404 and resolved blocker; internal backend cause is
not established merely by recovery. Do not retry denied writes, patch/proxy
collection or repeat unchanged implementation evidence.
Later canonical/Wiki commits are documentation-only, not a runtime redeploy.
The fullscreen version below remains compatible rollback evidence.

<a id="current-production-native-workspace-fullscreen-434"></a>

## Historical production: native workspace fullscreen (#434)

#435/#436 deliver application **`96a71b9ce6959e3df7bcddb34b6401f6dee47929`**,
Worker **`2c9aed04-3e82-4fef-8154-ac52ea6e2d03`**, published
**2026-10-11T13:39:19Z**. Assets: `index-CNbqw4Sm.js`,
`index-BQuWWmR1.css`, shell `0e0c9a6c27f167155e96`. Accepted implementation
`e8e3f8b5ffb43d11d96efa78b1962e16f397daa2`, final dev
`f535d46736453a4adfbd12e620ab1a44278f15c0` and runtime share complete tree
`f28a524f0e9d8987a3cae8a1286f103e94542f80`.

Feature/initial-dev checks 38143156406 /38143326003 passed. One actual
hosting-documentation history conflict required tree-neutral #437 and
38143616199. Its sole dev merge-method exception was immediately restored
at 13:34:45 UTC; original configurable dev/main safeguards and repository
merge/deletion settings were deep-equal. Exact-dev/release-PR checks
38143734970 /38143739102 and
[exact-main Validation 38143846768](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/38143846768)
passed. Serialized [deployment 38143961058](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/38143961058)
and both-origin unchanged full strict smokes passed.

Standard native fullscreen owns the entire existing app-shell: Settings /
View entry and a reachable 44px Exit beside North. HISTORY, captured paths,
raw camera, one map, normal Escape outside fullscreen and the six dock slots
remain. No CSS imitation, automatic reentry, prefix layer, persistence,
orientation/keyboard lock, provider, dependency, endpoint/binding or new
camera/resize controller. Actual resize still uses ordinary full-canvas
filtering, the 100km cutoff, cadence/backoff, MQTT reuse and orbital deadlines.
All enabled OCI private-aircraft/photo/route/curated/Starlink/marine/board
inputs, atomic protected secrets and serialization remain.

Required local **178 suites /1,624 tests** and ten qualified native local
layouts, 30 panels, four historical inspectors, captured Return, two globe
views, map drag, native exit/rejection and failed-exit recovery are accepted.
Focus and short-landscape defects were corrected together, not waived.
At **13:40:36-13:40:46 UTC**, ordinary installed REFRESH APP replaced
`index-2lX6Irkf.js` with the final bundle and retained raw saved/history/root
identity. Light 390x568 touch and Dark 1280x900 Space native entry/exit kept
raw camera and one vector canvas, reachable 44x44px Exit and Settings focus
return. Native transport/clock, zero exceptions/orbital reads and no response
fixtures passed; independent visible PARTIAL remains qualified.

Physical Escape is not claimed after macOS denied scoped input (1002).
Native `document.exitFullscreen()` is proved. Chrome reset actual pre-entry
scale 2 to native-fullscreen scale 1; the nominal 2x image is not enlarged
fullscreen proof. Local protocol/mode fixtures and focus/device emulation
remain explicit, not physical-device or OS-hidden evidence.
See [testing](Local-Development-and-Testing#native-workspace-fullscreen-434).

Compatible rollback is the compass application `2748f4db...` /
Worker `0d847e8a...` below, with the same inputs and no saved-data reset.
No new rollback drill or cosmetic redeployment. Canonical #438/#439
publishes documentation-only main
**`529c8726ab40a015a369ec9a55749de0229f0c6b`**; exact-main
[Validation 38144874544](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/38144874544)
passed. #438 retains accepted documentation tree
`debe4889317b9d73732c96b8c40912b5c49089ab` after its two real conflicts;
the sole dev merge-method exception was restored at 13:49:30 UTC and
deep-equality verified. No separate ancestry PR or repeated source/provider
acceptance. All three canonical files were anonymously byte-verified at
13:52:21 UTC. Final Wiki identity and public byte verification are recorded separately on
[#434](https://github.com/vasilyevstan/LiveTrafficStan/issues/434), not as a
new runtime SHA. See the
[canonical receipt](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/hosting-and-deployment.md#native-workspace-fullscreen-production-receipt-2026-10-11).

<a id="current-production-contextual-reset-north-428"></a>

## Historical production: contextual reset north (#428)

#429/#430 deliver application **`2748f4dbd0cce5ad71b295ee25973ebddbf02907`**,
Worker **`0d847e8a-c8d4-435a-8e0b-77cc7f80cae9`**, published
**2026-10-10T20:43:13Z**. Assets: `index-2lX6Irkf.js`,
`index-Cnzw5_2m.css`, shell `a19609ab669c520d5b30`. Implementation
`64f64efac9f3c6290f3dbe010aeebad3787cf730`, dev
`e0d5e59f93964a1f23eeafb834d308add4d6a655` and runtime have equal trees.
Feature/dev/release-head checks 38084430995 /38084553059 /38084615840 and
[exact-main Validation 38084708449](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/38084708449)
passed without ancestry/protection changes.

[Deployment 38084765704](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/38084765704)
published but its Action **failed** on immediate private-aircraft `504`.
The predecessor had already shown `200`/`503`. Unchanged full strict smokes
subsequently passed on workers.dev at 20:44:35 and trackstan.xyz at 20:44:54,
at this exact SHA. No redeploy, weaker assertion or infrastructure fix.
Retain the failure and partial state; do not claim uninterrupted availability.

The 44px contextual bearing-only compass preserves actual location,
zoom/tilt/projection, HISTORY and captured paths/Return. Historical inspectors
recover their full reserved 70px row after reset. Required **177 suites /
1,601 tests**, qualified six-layout/globe/keyboard/2x/Return evidence and
four corrected historical mobile views are recorded in
[testing](Local-Development-and-Testing#contextual-compass--reset-north-428).

Normal REFRESH APP began at 20:45:30, changing `index-BGCLjay2.js` to the
accepted source and preserving raw preferences/history/database/root identity.
After credits obstructed observer setup, the completed update was reused.
Only the observer-owned Flat setup was restored through trusted Auto globe
input before a strict recheck; no storage edits or second update.
At **20:50:25-20:50:31 UTC**, actual touch 390x568 and Enter 1280x900 resets
reached north with exactly unchanged center/zoom/pitch, Auto globe, one vector
map, canvas focus and zero orbital reads/exceptions. Native transport/clocks
are real; focus/device emulation remains qualified.

All enabled OCI private-aircraft/photo/route/curated/Starlink/marine/board
inputs and atomic secrets remain. No new provider, dependency, backend,
persistence or scheduler. Compatible rollback is prior application
`d9fb33b00a9ce0e73123b7fe3d0b4c512ec30e47` /
Worker `7dd064d4-f151-431e-8db7-6bf7772bc104`; no new drill or data reset.
Later canonical/Wiki publication does not replace the runtime source.
Canonical #431/#432 publishes documentation-only main
**`02c7c5fe99c61c11a0a4d37167931a549429775c`**; exact-main Validation
[38086347914](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/38086347914)
passed. Three real documentation history conflicts required tree-neutral
#433, retaining accepted tree `a5b116922ef247e7bb24ee9c1f550851939290ee`
and final dev `11fa38dabd80164c2237f1da53d46310ce9abb70`. Its narrowly
guarded dev merge-method exception was immediately restored and deep-equality
verified; main rules and repository settings were unchanged. No source
review or accepted native/provider evidence was repeated. The final #428
receipt records this Wiki revision and public canonical/Wiki/runtime checks.
See [the canonical receipt](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/hosting-and-deployment.md#compass-reset-north-production-receipt-2026-10-10)
and [#428](https://github.com/vasilyevstan/LiveTrafficStan/issues/428).

<a id="current-production-compact-inspectors-and-north-up-paths-420"></a>

## Historical production: compact inspectors and north-up paths (#420)

#421/#422 delivered the compact fixed identity/action header, persistent
corner 44px X, full-width body and north-up Show path. Initial application
`62826ef1240c5ee9b17001ceea7862f4a05f433f`, Worker
`f7da9464-241d-4f26-9a1c-2eace0d72dde`, passed its checked deployment and
real MEGASTAR inspector/photo/path acceptance. Its retained copy report
honestly failed on two previously untested three-line off/manual hints.

Focused #423, required exact-tree #425 and checked promotion #424 deliver
application **`d9fb33b00a9ce0e73123b7fe3d0b4c512ec30e47`**, Worker
**`7dd064d4-f151-431e-8db7-6bf7772bc104`**, published **10:44:52 UTC**.
[Exact-main Validation 38045829573](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/38045829573)
and [deployment 38045908660](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/38045908660)
passed, with unchanged strict-SHA smoke on both origins. Assets are
`index-BGCLjay2.js`, unchanged `index-vg9GFLql.css`, shell
`c303246264f4bac339f0`. Accepted source `84bdc2aee804acb3d6fad3fac4aa64cf8bcdb919`,
final dev `159770d7b2a6d3a5bce1feae422e12ebc263637a` and runtime have the
same tree. One genuine testing-guide ancestry conflict required #425; its
narrow dev merge-method exception was restored and deep-equality verified
in finally without changing other protections or repository settings.

Required local gates passed 176 suites /1,573 tests. Core 36-layout,
104-copy-view, whole-photo, disclosure/map-drag, magnification and local
aircraft/ship north-up evidence is reused. At 10:25:56 UTC, six real MEGASTAR
views plus 2x and **38 -> 0 -> 38** passed; one history, three Portnet and one
graph read returned 200 on capture. No complete-voyage or real-aircraft
route claim is made. At **10:46:20-10:46:36 UTC**, another genuinely new normal
REFRESH APP preserved raw preferences/history/database/install identity and
twelve actual copy views passed, exactly two lines at 223/225px, with reachable
full sample limits and zero catalog/journey requests or application exceptions.
GPT-5.5 reviewed only the new copy delta; unchanged core/provider reviews
were not repeated. Explicit focus emulation and callback/local-fixture
qualifications remain; no physical-device guarantee.

All production inputs and atomic secrets remain. No new provider, dependency,
binding, migration, persistence or scheduler. An aircraft 503 was not hidden;
later strict smoke passed, not an uninterrupted-availability claim.
Compatible rollback is `62826ef...` / `f7da9464...` through the existing
guarded workflow and unchanged inputs; no new drill or data reset.
Later documentation/Wiki commits do not deploy or replace the running SHA.
See the [canonical receipt](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/hosting-and-deployment.md#compact-inspector-production-receipt-2026-10-10).

Canonical #426/#427 publishes documentation-only main
**`c0cd50b9514f6ee62e301b6eb39cebceba18abf7`**; exact-main
[Validation 38046597043](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/38046597043)
passed. Its one actual testing-guide conflict was resolved inside #426
without changing the accepted documentation tree; the narrow dev method
exception was immediately restored and verified. All four canonical files
were anonymously byte-verified. This publication did not deploy or replace
application `d9fb33b...`; the prior receipts below remain historical.

## Historical production: modeled depths (#412)

Initial #413/#414 and the focused GEBCO correction #416/#417 deliver
application **`7e0b4954740cee10875e617ba206af5c6ecbe791`**, Worker
**`afd0d208-3d5e-42ca-af68-19b4fd357432`**, published
**2026-10-10 at 03:42:39.462 UTC**.
[Exact-main Validation 38021389170](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/38021389170)
and [deployment 38021460033](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/38021460033)
passed; both origins passed unchanged strict-SHA smoke. Production serves
`index-BKn_3kdg.js`, `index-BXOYQznj.css`, shell `ce842a2282cfc65f42bd`.
Reviewed source `aeacc104ec2fcb81d19edb95e6cef076f6b05d47` and checked dev
`acb75a09e8fa9e06d004bac3a63ce7c5b81c9d8d` have identical trees.

Default-on DEPTHS adds subdued water-only shading, sparse automatic values
and a remembered More/Layers control. Imagery/grid vintages, metre units,
LAT/MSL limitations and non-navigation context are explicit. No new backend,
dependency, secret, binding, deployment input or history record. Preserve
private aircraft, photos, plausible routes, both catalogs, supplemental
marine and airport boards, with the existing atomic secret path.

Local 176 suites /1,567 tests and required gates passed. GPT-5.5 accepted
the unchanged UI/map source and native evidence; Opus 4.8 accepted the data/
lifecycle scope and focused GEBCO fix. Real ancestry conflicts required
tree-neutral #415 and an ancestry parent within #416. Each narrowly guarded
dev merge-method exception was immediately restored and verified, without
changing other protections/settings or repeating source reviews.

At 03:19 UTC, actual EMODnet and matched imagery passed six desktop/mobile
Light/Dark layouts and 2x magnification, with 6 /3-4 /1-2 labels, 44px targets/
map strip, one map and approximately 58-92m regional values. Normal REFRESH APP
retained raw preferences/history/install identity. Its global failure was a
real 1x1 query defect, fixed rather than hidden.

At 03:45 UTC, the corrected normal update retained raw state and six actual
3x3-center, single-feature GEBCO requests rendered six Monterey values from
57 to 2,037m. At most two value requests ran together; no board or geocoder
request occurred. The later Center/global/Center camera-equality check passed.
The final observer incorrectly included predecessor 1x1 requests, then made
over-specific viewport/count/cache assumptions during completion. Failed
reports remain with accepted measurements; no repeated update, source edit
or deployment followed those observer issues. Native transport/clocks/
renderer/trusted inputs and explicit focus emulation are distinguished from
physical-device or new native-hidden-state claims. Full qualifications are
in [Testing](Local-Development-and-Testing#modeled-water-depths-412).

Immediate predecessor `f7e1caff624f2400f8d93382eae7af659bf7a870` /
`75cee82a-3388-442b-9655-d59a305e45ab` retains regional depths but has that
global-query defect. For complete depth removal, use the compatible journey
application/Worker below through protected rollback, preserving all inputs.
Older code can drop the unfamiliar depth preference on a normal save, but
private history/install identity need no reset. No new rollback drill.
Later documentation/Wiki commits do not replace this running application.
The [canonical receipt](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/hosting-and-deployment.md#modeled-depth-production-receipt-2026-10-10)
is authoritative.

Canonical #418/#419 publishes documentation-only main
`45f185a1f556636b84315b395bd7a4cc96285019`; exact-main Validation
[38023387814](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/38023387814)
passed. One actual testing-guide history conflict was resolved inside #418
with accepted whole-tree equality, not a separate workstream. Its narrowly
guarded dev merge-method exception was immediately restored and verified.
The source/native evidence was reused; this publication did not deploy or
replace the running application above.

## Historical production: captured journeys (#406)

Implementation #407 and checked release #408 deliver application
**`dc1144f182408687ff3fb06249b3c66398e57f74`**, Worker
**`0253b0ed-57f5-4cac-b85f-1e1708a9b307`**, published
**2026-10-10 at 01:35:18.396 UTC**.
[Exact-main Validation 38013588767](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/38013588767)
and [deployment 38013676975](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/38013676975)
passed, including both-origin strict smoke. The reviewed source
`abf36a02fbfb06cbd3235eaec38bc615eea4fd4e` and checked dev
`7aec342fe722cfcca2c8d64e49decccd486290a1` had identical trees; no ancestry
repair or protection exception was needed. Every production feature input,
atomic secret and technical gate remains.

Normal REFRESH APP and real-provider acceptance at **01:37:17-01:37:31 UTC**
loaded `index-62M7Yu4v.js`, `index-G89IhxQ2.css`, shell
`f39708f7820a3d662081`, preserving raw preferences/history/install identity.
One real AURELIE history GET and one Portnet GET returned 200; 53 received
points formed ten gap-separated observed segments. Missing current endpoints
stayed unknown, with no graph request or invented connector. Six native
desktop/mobile Light/Dark captures reused the same snapshot without refit or
new history work and retained one map, 44 px X, source-tail scrolling and
Return. Aircraft 200 supplied one object without an eligible airline callsign;
no real-aircraft journey is claimed. No board or geocoder request occurred.

[Testing](Local-Development-and-Testing#captured-journeys-406) distinguishes
the real-provider result from accepted aircraft/ship fixtures, model reviews,
native input and explicit focus-emulation/callback-selection qualifications.
The #400 application/Worker below is the compatible predecessor; preserve all
inputs and atomic secrets on the existing protected rollback path. No new
binding, schema, dependency, migration or rollback exercise was needed.
Later receipt/Wiki commits did not redeploy this application. Depths was
separate work at that milestone. The [canonical receipt](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/hosting-and-deployment.md#captured-journey-production-receipt-2026-10-10)
is authoritative.

Canonical receipt #409/#410 publishes documentation-only main
`9e1f8f79b3e470c4c395fcffab3c1f4bd76ee1ee`. Three actual squash-history
documentation conflicts required tree-neutral #411; its exact-head check
38014522861 and final dev/promotion checks 38014671645 /38014673598 passed.
Accepted content stayed unchanged; the narrow dev merge-method exception
was immediately restored/verified, with repository settings never changed.
This later documentation SHA is not the running application above.

## Historical production: persistent inspector X (#400)

Implementation #401 and checked release #402 deliver application
**`66743c394f6f89d613f6b06d373180435736db70`**, Worker
**`0ebf42fc-4ee2-428b-9496-a374f4422408`**, published
**2026-10-09 at 23:49:10.613 UTC**.
[Exact-main Validation 38006039275](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/38006039275)
and [deployment 38006173321](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/38006173321)
passed, as did strict smoke on both origins. No ancestry/protection change,
provider protocol, dependency, binding or credential change was needed.
Every existing production feature input remains enabled.

Normal REFRESH APP and native real-ship acceptance at 23:51:01-23:51:23 UTC
loaded `index-CcHJFLWJ.js`, CSS `index-ZvZI8BV2.css`, shell
`d042b07d8ef4d660975f`, retaining raw preferences/history/install identity.
Six Light/Dark desktop/mobile layouts plus 2x magnification retained the
44 px X at top/middle/bottom, zero content overlap, one scroll owner/canvas,
unchanged camera and visible focus return. All six object kinds were already
accepted in 36 local fixture layouts and reviewed with GPT-5.5 / Opus 4.8.
Native transport/clocks and explicit focus emulation are qualified; selection
used the application callback, not marker picking. No airport-board request
occurred; ordinary vessel-photo lookup returned 200 and independent aircraft
503 stayed truthful. [Testing](Local-Development-and-Testing#persistent-inspector-close-400)
and the [canonical receipt](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/hosting-and-deployment.md#persistent-inspector-close-production-receipt-2026-10-09)
preserve the complete evidence.

The ranked-ships application/Worker below is the compatible rollback; preserve
all inputs and atomic secrets. This UI-only release adds no migration or
duplicate rollback drill. Later documentation does not redeploy it.
Journeys and depths were not part of that inspector-only milestone.

Canonical receipt #403/#404 publishes documentation-only main
`2c86bb3355f9dc5e0b79964e3a32e83ee2a20387`. Its actual three-file
squash-history conflict required tree-neutral #405; the accepted tree stayed
unchanged and the narrow dev merge-method exception was restored and verified.
This later documentation SHA is not the running application above.

## Historical production: ranked ships in In view (#393)

Implementation [#394](https://github.com/vasilyevstan/LiveTrafficStan/pull/394)
and checked release [#395](https://github.com/vasilyevstan/LiveTrafficStan/pull/395)
deliver application **`28235e72acd9cc9c8b9ac47765dbf45160d59592`**, Worker
**`f61304d4-f235-4f73-bfbc-5aa7a62944b7`**, published on
**2026-10-09 at 14:08:45.521 UTC**.
[Exact-main Validation 37941701838](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/37941701838)
and [deployment 37941881006](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/37941881006)
passed, as did strict smoke on both origins.
Three actual documentation history conflicts required tree-neutral #396;
its checked merge preserved the accepted application tree and immediately
restored/verified the narrowly changed dev merge-method policy.

Ships adds a total cap of 20 Longest or Deepest draught results, not pagination
through every vessel. Existing filters apply, reported dimensions stay
explicit, unknowns are not inferred and ranking leaves the map unchanged.
More / Find retains ship search. The current private aircraft, photos/routes,
curated/Starlink, marine and airport-board inputs remain enabled; no provider,
Worker, schema, dependency or saved-preference change was introduced.

Normal REFRESH APP at 14:09:59-14:10:03 UTC replaced `index-DF3lrFa8.js`
with `index-CzqaQytu.js`, retaining raw preferences, history/database and
install identity. CSS remains `index-Dcf5hrs3.css`; shell is
`21cd527e5891f9b89f55`. A later observer incorrectly toggled already-disabled
clustering; the completed update was retained and only that observer
assumption was corrected.

Real production acceptance at 14:12:54-14:13:21 UTC passed twelve Light/Dark
rankings/layouts at 1280x900, 390x568 and 315x517. The initial view contained
38 length-qualified /34 draught-qualified ships, 20 listed, with maxima
333 m /10.3 m. The narrow view correctly listed its 19 usable draughts.
These are time-qualified observations, not promised coverage or fixed counts.
One canvas/outer scroll owner, six slots, 44 px targets/map strip and ordinary
keyboard/touch selection remain. The selected photo lookup returned `200`
without moving the camera; this is not a new image-rendering claim.
ORBITS stayed opt-in, both routes were read once after enable, and no board
request occurred. Aircraft returned `200` then an independent `503` also
seen in the predecessor. Native fetch/WebSocket/clocks and explicit focus
emulation are distinguished from physical-device/OS-visibility evidence.

The #386 application/Worker below is the compatible rollback; preserve all
inputs and atomic secrets. No new disabled baseline or rollback exercise was
necessary. Receipt/Wiki commits do not replace the running source or trigger
deployment. See the
[canonical receipt](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/hosting-and-deployment.md#ranked-ships-production-receipt-2026-10-09)
and [qualified acceptance](Local-Development-and-Testing#ranked-ships-in-in-view-393).

## Historical predecessor: In view and automatic Starlink inclusion (#386)

Implementation [#387](https://github.com/vasilyevstan/LiveTrafficStan/pull/387)
and checked release [#388](https://github.com/vasilyevstan/LiveTrafficStan/pull/388)
deliver application **`a342b3095048f4073d453555e0b5538ff3a063dc`**, Worker
**`796febd2-9983-4ed4-b8b9-9a7812170c8a`**, published on
**2026-10-09 at 07:37:32.405 UTC**.
[Exact-main Validation 37899681346](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/37899681346)
and [deployment 37899985158](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/37899985158)
passed, as did strict smoke on workers.dev and trackstan.xyz. No ancestry
synchronization or protection change was needed.

The small In view panel sits below desktop Settings and opens from mobile
Settings without adding a dock slot. It lists current aircraft and unique
exact-NORAD modeled objects in 20-row pages. The bounded Starlink sample follows
ORBITS; ORBITS remains opt-in. All existing private-aircraft/photo/route,
curated/Starlink, marine and airport-board deployment inputs remain enabled.
There is no backend/schema/provider/cadence change.

Normal REFRESH APP at 07:47 UTC changed `index-xoDcN1BD.js` to
`index-DF3lrFa8.js`, retaining unrelated preferences, history settings/database
identity and root install scope/controller. The final 07:57:24-07:58:03 UTC
receipt reuses that transition/eight general layouts and measures twelve
In view Light/Dark desktop/mobile layouts. One canvas/outer scroll owner,
six dock slots, 44 px targets and a 44 px mobile drag strip remain.
Real catalogs yielded 951 unique modeled objects, 384 shown, reachable over
48 pages; one read per route followed ORBITS enable, with zero startup reads.
Aircraft independently returned `503` then `200`; continuous availability is
not claimed. These counts are time-qualified, not fixed coverage targets.

**Qualification:** browser focus emulation was required when the retained tab
stayed natively hidden despite activation. Renderer, trusted input, network and
clocks remained real. No physical-device or fresh native hidden-state pass is
claimed; unchanged prior hidden-worker evidence and current deterministic/local
HISTORY/off/on evidence are reused. Version-1 hydration correctly ignores the
retired opt-out without a startup rewrite; a normal preference save removes it.
Observer corrections did not change or redeploy the application.

The compatible predecessor is the airport application/Worker below. No new
disabled baseline or duplicate rollback rehearsal was necessary. Existing
recorded-version rollback preserves all inputs and atomic secrets; the old UI
uses its default for an already removed Starlink field. Later documentation
commits do not replace the running application SHA or trigger a redeployment.
See [canonical receipt](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/hosting-and-deployment.md#in-view-production-receipt-2026-10-09)
and [qualified acceptance](Local-Development-and-Testing#in-view-and-automatic-starlink-386).

## Historical predecessor: on-demand airport boards (#46)

Implementation [#381](https://github.com/vasilyevstan/LiveTrafficStan/pull/381)
and checked promotion [#382](https://github.com/vasilyevstan/LiveTrafficStan/pull/382)
delivered application **`c0ed2bea4e6291bcb4054df28482fd564012c676`**.
Exact-main [Validation 37851146321](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/37851146321)
passed. The final restored Worker was **`701561eb-4654-492d-b800-3eea5be8978b`**,
reported at **2026-10-08T22:17:27.063Z**.

| Stage | Actions run | Worker version |
| --- | --- | --- |
| Compatible boards-off baseline | [37851712441](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/37851712441) | `6e6e4a72-be9e-402b-aa6a-0b4aef5cfbc6` |
| Initial boards-on activation | [37851931661](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/37851931661) | `7f7febad-898f-427d-9aa0-cdbb220610ba` |
| Actual boards-off rollback | [37852222944](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/37852222944) | `6e6e4a72-be9e-402b-aa6a-0b4aef5cfbc6` |
| Final boards-on restoration | [37852403590](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/37852403590) | `701561eb-4654-492d-b800-3eea5be8978b` |

All four Actions passed their unchanged strict-SHA smoke. Final workers.dev
and separate final trackstan.xyz smoke passed. Every stage preserved
`aircraft_delivery=oci-private-relay`, aircraft photos, plausible routes,
curated orbits, Starlink and marine supplementation. Production serialization,
exact-current-main checks and protected atomic secret installation remained.

Native Chrome 155 **REFRESH APP** at 22:14:11-22:14:23 UTC retained
preferences, history settings/database identity and root install scope/
controller, changing `/assets/index-BKUwtJ6p.js` to
`/assets/index-xoDcN1BD.js` (shell `bb6eaa63cc2390ecd8a1`).
A single explicitly loaded real EETN board returned ten arrivals/eight
departures. Final restored acceptance at 22:18:05-22:18:13 UTC returned
ten arrivals/nine departures through one more explicit load.
Light/Dark at 1280x900 and 390x568 preserved one vector canvas, 44 px
controls, reachable source credits and a 72 px mobile map gap. Direction,
theme, resize and scrolling made no extra board requests.

The final board remained `200` during an independent aircraft `503`, already
observed in the predecessor baseline. No uninterrupted provider availability
is claimed. [Testing evidence](Local-Development-and-Testing#on-demand-airport-board-acceptance-46)
distinguishes real aggregates from invented regression fixtures and does not
archive raw flights or real-flight screenshots.

The primary rollback is the updated-source boards-off baseline above, not a
version predating `AirportBoardCoordinator`. Retain the class identity and SQL
quota/reset/retry state; do not delete/reset it. Restore with the ordinary
deployment workflow and atomic secrets file, never standalone secret writes.
The complete command and flag contract are in the
[canonical deployment guide](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/hosting-and-deployment.md#airport-board-activation-and-rollback).
Later documentation/Wiki commits do not redeploy the application or replace
that release's source SHA. In view and automatic Starlink inclusion were not
part of the airport milestone; their separate release is recorded above.

## Historical predecessor: local malformed-coordinate rejection (#297)

Implementation [#377](https://github.com/vasilyevstan/LiveTrafficStan/pull/377)
and normal promotion [#378](https://github.com/vasilyevstan/LiveTrafficStan/pull/378)
delivered application `478d4b65d6c99606da77ac82f0105355547c2314`,
Worker `e4806d80-c850-4390-a1cd-e085d7aae613`, at
`2026-10-08T15:58:06Z` (deployment-log time).

| Gate | Accepted evidence |
| --- | --- |
| Feature source | `2d07f0a7cc804168af3c3a0f9cd663876ffde1f5`; Validation 37804047849 passed |
| Dev / accepted tree | `71001b06ea1cb261599da02a96266dc1c41680e6` / `c06acbf03ca4049ea65b66d101f0a556c63b30e4` |
| Dev and promotion CI | 37804274354 and 37804459313 passed |
| Exact-main validation | [37804694249](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/37804694249), passed; main preserves the complete accepted tree |
| Serialized deployment | [37804911930](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/37804911930), passed including strict-SHA workers.dev smoke |
| Custom domain | The unchanged full strict-SHA smoke also passed on `https://trackstan.xyz` |

Only the parser's numeric-intent recognizer, deterministic cases and directly
related documentation changed. No ancestry synchronization, administrator
merge exception, deployment-policy change or new provider component was needed.
All existing production inputs remain enabled.

Native Chrome 155 **REFRESH APP** acceptance at `15:59:30Z-15:59:42Z` replaced
`/assets/index-2GZGIX9_.js` with `/assets/index-BKUwtJ6p.js`
(shell `1035773c46f9c64993a2`). Preferences, history settings, database identity,
root scope and service-worker controller URL survived unchanged.

At 1280x900 Light and 390x568 Dark, each of `59..450, 24.760`,
`--59.450, 24.760` and `59.450, ++24.760` produced a visible accessible error
with zero Photon attempts and identical view/camera/navigation revision.
One MapLibre canvas remained, with 277 and 88 rendered vector features in the
sampled layouts. Corrected coordinates navigated locally and Center returned
to the original Home. Native keyboard, mouse and emulated touch worked.

Traffic, clock, fetch and WebSocket were native. A Photon-only fail-closed
guard would have intercepted an erroneous submission; none occurred.
Named-search preservation was tested separately with a local fixture, not a
live geocoder call. Production aircraft `503` had the exact new release header
and remained truthful PARTIAL; uninterrupted provider availability and
physical-device coverage are not claimed.

Canonical docs shipped with the application; this Wiki publication does not
redeploy it. Compatible rollback is predecessor application
`e29c7d590579c7ab8a1a62426596ee2fd536e574` /
Worker `04aaae4b-0f43-469c-9b47-69d6008c8550`. It would restore the input defect
but requires no migration or deletion of preferences/history. No new rollback
exercise was needed or claimed.

## Historical predecessor: reviewed satellite context (#369)

Both <https://trackstan.xyz> and the retained workers.dev origin pass full
strict-SHA smoke at application `e29c7d590579c7ab8a1a62426596ee2fd536e574`,
Worker `04aaae4b-0f43-469c-9b47-69d6008c8550`. Exact-main
[Validation 37691865721](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/37691865721)
passed. Implementation [#374](https://github.com/vasilyevstan/LiveTrafficStan/pull/374),
required tree-neutral ancestry [#376](https://github.com/vasilyevstan/LiveTrafficStan/pull/376)
and normal promotion [#375](https://github.com/vasilyevstan/LiveTrafficStan/pull/375)
preserve complete accepted tree `e306d5347c33ef59c66a8035634607d503db67c1`.

[Deployment 37691998924](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/37691998924)
published that Worker at `2026-10-07T21:49:32.829Z` (log time).
**The Action remains failed:** immediate smoke rejected an aircraft release
header mismatch. A later unchanged full strict smoke passed on workers.dev
and then trackstan.xyz. No assertion was relaxed, no code was changed and no
duplicate deployment was made. Preserve both the initial failure and the
successful public rechecks; do not call the failed workflow green.

The isolated production Chrome 155 predecessor was recorded at 21:40:11 UTC.
Native **REFRESH APP** activated the waiting update during
21:51:17-21:51:42 UTC, from `/assets/index-B2IqXefs.js` to
`/assets/index-2GZGIX9_.js`, shell `1046a50eaa43ca105549`.
Preferences, private-history settings, database identity and root install
scope/controller were retained.

No production provider fixtures or URL blocking were used. Eight general
layouts and eight selected-context Light/Dark layouts retained one canvas.
Real COSMOS 1953 catalog selection, pinned Wikidata/CC0 facts, accessible
source/reference links, native touch reselection, the existing More focus
fallback and actual community hover passed. Hubble still decoded its exact
reviewed image; an unreviewed rocket body and COSMOS did not borrow it.
There were zero startup catalog calls, one opted-in catalog call, zero
Wikidata/N2YO/license calls, one Hubble image fetch and no runtime exceptions.
Aircraft `200` followed by `503` remained truthful independent PARTIAL;
uninterrupted provider availability is not claimed.

![Production COSMOS 1953 community context](https://github.com/user-attachments/assets/65d2e1db-049a-4367-87e7-7e5544bfd099)

All existing production feature inputs, provider routes, schedules, secret
boundaries, origin/install identity and user state remain. Compatible rollback
is predecessor application `14f5b2605170d0fbdb0721f6424f2dd940bb8098` /
Worker `cf2bab71-790f-4df1-86c7-b387006f08d6`; no new rollback exercise is
claimed. Canonical docs shipped with the application. This later Wiki commit
does not redeploy it.

## Historical predecessor: sampled zoom-out context (#370)

Both <https://trackstan.xyz> and the retained workers.dev origin serve
application `14f5b2605170d0fbdb0721f6424f2dd940bb8098` /
Worker `cf2bab71-790f-4df1-86c7-b387006f08d6`.
[Exact-main Validation 37658197707](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/37658197707)
and [serialized deployment 37658364483](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/37658364483)
passed. Wrangler reported that version at `2026-10-07T17:21:50.015Z`
(deployment-log time). Full exact-release smoke passed on workers.dev in the
workflow and separately on trackstan.xyz.

Implementation [#371](https://github.com/vasilyevstan/LiveTrafficStan/pull/371)
accepted source `37446ef4e36c92c7214999c9ccc4fd2bc90aa5d2`.
The initial promotion had an actual three-file `CONFLICTING`/`DIRTY` state.
Required zero-content [#373](https://github.com/vasilyevstan/LiveTrafficStan/pull/373)
used the established narrow merge-method exception only after exact CI,
unchanged references, current-main ancestry, zero tree difference and resolved
review-thread checks. No protection was disabled or source review repeated.
Normal application promotion
[#372](https://github.com/vasilyevstan/LiveTrafficStan/pull/372) then passed.

Final dev `40660fd6e3e1a707773b357f4c88f7b79eb80e15`, implementation and main
share complete tree `d2fc2d3ba04c48ec153bb253b98e14555576f216`.
Feature CI `37656771345`, initial dev `37657286775`, ancestry `37657776295`,
final dev `37658010767` and promotion `37658018660` passed before exact-main
validation. Canonical docs are included in that application source; this
later Wiki publication does not redeploy it.

The accepted bundle is `/assets/index-B2IqXefs.js`, unchanged
`/assets/index-B1F3hO29.css`, and shell `ca4c967cf53711f78a35`
(11 URLs / 3,482,244 bytes). Required local gates passed with 1,237 tests in
148 files. [Local Development and Testing](Local-Development-and-Testing)
keeps the synthetic fixture/frame evidence separate from production below.

### Actual installed-app and real-provider hand-off

A clean Chrome 155 predecessor installation was recorded at
`2026-10-07T17:04:45.013Z`. Native **REFRESH APP** activated a genuinely waiting
update in that same tab during `17:22:57.791Z-17:23:49.286Z`:

```text
before: /assets/index-D2f4i2LA.js
after:  /assets/index-B2IqXefs.js
```

Preferences were byte-identical immediately after update, including Dark,
Auto globe, layers, ship filters, disabled clustering and trail settings.
History settings remained absent; `livetrafficstan-history` stayed version 2,
and root scope/controller/manifest identity remained. No historical rows were
seeded or claimed verified. Both predecessor/current shell caches remained.

Eight Light/Dark production layouts at 1280x900, 390x844, 390x568 and 315x517
kept real vector features, one canvas, reachable Center and no horizontal
overflow. The changed behavior then passed without fixture routing, provider
blocking or fetch/WebSocket/clock replacement:

- The eligible local view rendered four real aircraft and 32 ships.
- At zoom 7.7 the context source sampled two aircraft and five ships at
  unchanged observed coordinates. The settled Light-style render confirmed
  those same counts; the regional screenshot also shows the bounded sample.
- At zoom 5.6, the settled narrow view retained one aircraft and one ship
  after the 21-second paused dwell. The visible compact label says last-local
  sample and not wider live coverage.
- A trusted sample click opened no selection/details. Samples had no
  interpolation or trail. At zoom 3 both source and rendered traffic were zero.
- Native touch Center restored eligible traffic: four aircraft and 45 ships
  in that later window, the saved clustering/interpolation behavior and the
  same canvas. These time-qualified counts are not coverage guarantees.
- The paused dwell added no aircraft, marine REST, WebSocket or catalog
  request. ORBITS stayed off with zero catalog requests. No browser exception
  occurred.

An immediate source read can precede MapLibre's worker/render commit; the
receipt preserves those intermediate counts and uses settled rendering,
not source membership alone, for visible-marker claims.

![Actual production regional last-local sample](https://github.com/user-attachments/assets/95632d6a-689f-400b-84f8-796dfd1ece1b)

![Actual 315 x 517 production hand-off with reachable Center](https://github.com/user-attachments/assets/8f0670b0-aa07-4c4c-b050-42dff8a3b9dc)

The initial browser window received two aircraft `503` responses followed by
`200` recovery through the existing lifecycle, all carrying the exact new
release header. Uninterrupted provider availability, worldwide coverage and
physical iOS/Android acceptance are not claimed.

### Preserved inputs and compatible rollback

Private OCI aircraft delivery, aircraft photos, plausible routes, curated
orbits, Starlink and marine supplementation remain enabled. No provider,
backend, credential, data format, stored preference or private-history schema
changes. Both origins and atomic secret delivery remain.

The compatible predecessor is application
`c925546dc1d722658e4a80a3052dddd1d03ab824` /
Worker `66c72f1d-cb58-497d-87d4-8b3a8c9145bc`. Restoring it with the preserved
inputs returns to the prior hide-all wide-view display without clearing user
state or expanding queries. A new rollback exercise is not claimed.
[#370](https://github.com/vasilyevstan/LiveTrafficStan/issues/370) carries the
final publication receipt. The globe/control receipts below remain historical.

## Historical production: smooth automatic globe (#163)

At this earlier release, both production origins served
application `c925546dc1d722658e4a80a3052dddd1d03ab824` /
Worker `66c72f1d-cb58-497d-87d4-8b3a8c9145bc`. Exact-main Validation
[37549709206](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/37549709206)
and serialized deployment
[37549847306](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/37549847306)
passed. Wrangler reported the installed version at
`2026-10-07T00:03:57.533Z`; this is deployment-log time, not a separately
queried exact publication timestamp. Full exact-release smoke passed in the
workflow on workers.dev and separately on trackstan.xyz.

Feature #363 supplied accepted implementation
`90198f9f9ed87dc8f77b5342d1dbd03b545482dc`. Required zero-tree #365 resolved
an actual squash-ancestry conflict. Documentation-only #366 corrected obsolete
Mercator-only wording in the dedicated orbital guide before normal promotion
#364. Final dev `6faa7bcaed86a9cd8c400a52b4b264e1b11f364e` and running main
share complete tree `5631b0fb742661b0b7ab4253e1dc28b91ebbab89`.
Feature CI `37548093022`, ancestry CI `37548665761`, docs CI `37549248240`,
final dev/PR CI `37549563857` / `37549568128` and exact-main CI passed.
No source re-review was invented for unchanged runtime code.

The application uses native MapLibre globe/Mercator interpolation at zoom
11-12 on the same map. Auto globe is the approved default; Flat is a separate
Appearance preference. Public surface/pole guards keep unsafe geometry out of
traffic queries and orbital crossing counts without weakening the existing
100 km bound. No backend, provider, credential, dependency or data-format
migration is involved.

The accepted production-input bundle is `index-D2f4i2LA.js` /
`index-B1F3hO29.css`, shell `fd125b48a0f5ce24e66f` (11 URLs / 3,479,905
bytes). Required local gates passed with 1,219 tests in 147 files.
[Local Development and Testing](Local-Development-and-Testing) records
native geometry, poles, antimeridian, tilt, style failure, negative camera,
back-side pixels/picking, physical-worker lifecycle and reduced-motion
evidence. Those qualified local fixtures are not the production proof below.

### Actual installed-app and production browser evidence

A genuine visible predecessor tab was established before deployment at
`2026-10-06T23:46:42.815Z`, with an aircraft `200` carrying the previous
`bff3a17b...` release header. During the update run beginning
`2026-10-07T00:05:55.339Z`, **REFRESH APP** activated a genuinely waiting
worker and reloaded that same tab:

```text
before: /assets/index-2mBQ3GGV.js
after:  /assets/index-D2f4i2LA.js
```

The complete legacy Dark/metric/layer/filter/trail preference value was
unchanged immediately after update; its absent projection field resolved to
Auto globe without overwriting it. History settings remained absent,
`livetrafficstan-history` remained version 2, and root install scope/controller/
manifest identity remained unchanged. No historical rows were seeded or
validated. The actual predecessor shell `6920937cff508c7ba3d6` and current
shell `fd125b48a0f5ce24e66f` remained after activation; the older third shell
was removed.

Eight real production Light/Dark layouts at 1280x900, 390x844, 390x568 and
315x517 passed with rendered vector features, one retained canvas, reachable
Center and no horizontal overflow. The later globe observer initially read
a missing/wrong viewport field. Both observer failures are preserved; the
already completed update/layout evidence was reused, not rerun or described
as a second update.

The corrected native production continuation at
`00:11:33.546Z-00:11:46.934Z` used that same updated tab, with no fixture
transport, clock replacement or provider interception. It confirmed:

- real Auto globe/Flat controls and a visible spherical vector Earth;
- 108 recorded transition frames, including eight intermediate native
  projection states during the 12.25-to-2 camera animation; this production
  window is distinct from the earlier local smoothness measurement;
- truthful aircraft/ship pause and unavailable orbital map/crossing counts
  at globe scale, not a zero/full-world claim;
- one actual same-origin catalog `200` with the new release header: 464
  accepted records and 443 safe modeled positions in that window; those
  counts are not a claim that every modeled point is front-side visible;
- actual native selection of ACS3 / NORAD `59588`, retained across Light
  theme restoration in the same canvas, with its reviewed purpose and
  explicit unavailable-image wording;
- trusted touch on both 110x40 px projection buttons at 315x517, no horizontal
  overflow, and native Center restoration to eligible Home framing
  (62.047 km full-canvas enclosing radius in the measured desktop view);
- one catalog request, zero browser CelesTrak/geocoder requests, and no
  runtime exception. Default/off startup remained request-free.

![Actual production globe with selected ACS3 and truthful wide-view states](https://github.com/user-attachments/assets/2ce4e926-8805-4a78-8b33-50203d9879e6)

The initial production window included aircraft `200` and `503`, while the
final continuation received `200`; truthful partial operation was preserved.
This release does not promise uninterrupted availability or repeat unrelated
photo/provider-coverage acceptance. Normal Chrome 155.0.8059.39 and emulated
sizes/native input are not physical iOS/Android acceptance.

### Preserved inputs and compatible rollback

Private OCI aircraft delivery, aircraft photos, plausible routes, curated
orbits, Starlink and marine supplementation all remain enabled. Both origins,
DNS, bindings, credentials, atomic secrets-file delivery, production
serialization, provider cadence/connections, Home, history and install
identity are unchanged.

The compatible predecessor is application
`bff3a17b03b4ca651c9edb7c1c316e974351b725` /
Worker `d7c9ea18-2a5b-4015-a7fa-d48a98d8517c` (#359). Flat is the immediate
display alternative. Operational rollback restores that previous Worker
without site-data clearing; older code ignores the added stored field but
rejects new projection-bearing share fragments. Existing compatible rollback
evidence is preserved, not relabeled as a new drill.

Canonical documentation is in running main; this Wiki publication does not
redeploy the application. The public [#163 delivery receipt](https://github.com/vasilyevstan/LiveTrafficStan/issues/163)
links the exact publication. Airport-board #46 is the next separate requested
reassessment; other improvement proposals remain unapproved.

## Accepted browser zoom controls (#359; historical)

Both <https://trackstan.xyz> and the retained workers.dev origin served
application `bff3a17b03b4ca651c9edb7c1c316e974351b725` /
Worker `d7c9ea18-2a5b-4015-a7fa-d48a98d8517c`.
Exact-main Validation
[37535689006](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/37535689006)
and deployment
[37535938937](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/37535938937)
passed. Wrangler reported the installed Worker version around
`2026-10-06T21:45:13Z`; this is deployment-log time, not an independently
queried exact publication timestamp. Full exact-release smoke passed in the
workflow on workers.dev and separately on trackstan.xyz.

Checked #360 supplied the repair. Checked, zero-content #362 resolved an
actual squash-ancestry conflict before normal release #361. The accepted
implementation `eaffa5ff6bb8764035055c65fd8ad74474d03c94`, promotion head
`bea56bc1afed96277a6b345867edd83d7ec971bd` and running main have the identical
complete tree `f08e389a884cfbac7e68baf0591796fe42f3cacf`.
Required local gates included 1,206 tests in 146 files; exact-head promotion
checks and exact-main CI passed. No ruleset or technical safeguard changed.

The visible viewport now anchors header, dock, panels and native credits,
including native magnification offsets, while the full map canvas and
enlarged text remain unchanged. Only compact closed header/dock surfaces
ignore page-pinch/Ctrl-wheel; intentional Ctrl-wheel there is also ignored.
Open panels, browser keyboard/menu zoom, ordinary scrolling and map gestures
remain usable.

Normal Chrome 155.0.8059.39 production acceptance at
`21:58:52.479Z-21:59:24.911Z` covered eight Light/Dark layouts, twenty native
zoom/offset states and twenty-four recorded trusted-pointer targets. It
exercised magnified reload, native panel scrolling, actual keyboard/touch
Center restoration and a selected real KERDA inspector with Settings open.
One canvas and real vector rendering remained, with no runtime exception.
These are desktop-browser/native-input and emulated-size checks, not proof
for every browser or physical phone.

The original artificially frozen test tab remained hidden, so its attempted
update is retained as a harness failure. A genuinely visible tab reopened in
the same profile already received current HTML through ordinary navigation.
In that tab, the real **REFRESH APP** action activated the genuine waiting
service worker and reloaded the document; the resulting worker was activated,
with no waiting worker and a controller. Both sides already used
`index-2mBQ3GGV.js`, so this is not claimed as an old-to-new script transition
inside the original tab. The baseline preference value, optional-history
setting, root scope/controller and `livetrafficstan-history` version 2 were
preserved. Historical rows were not seeded or validated. Shells
`6920937cff508c7ba3d6` and `a7c0db79c7670bd4e957` coexist normally.

Native fetch, WebSocket and clock were not replaced. Aircraft responses
included `200` and `503`, with truthful PARTIAL operation; uninterrupted
provider availability is not claimed. Production vessel-photo metadata
returned `200`, but this controls release does not repeat the earlier
photo-coverage acceptance.

All existing private-aircraft, photo, route, curated/Starlink and marine
supplement inputs remain enabled. DNS, bindings, credentials, atomic relay
secret handling, provider cadence/connections, Home, history and install
identity are unchanged. The immediate compatible fallback is
`bc7c18224c4c07b8814a4e33f4b643ff0ccceba4` /
`33866cbb-ad29-4361-af0c-ce0842e18a26`; rollback also restores the old zoom
defect. No extra rollback drill or data clearing was performed.

Canonical documentation is in the running source; the
[#359 receipt](https://github.com/vasilyevstan/LiveTrafficStan/issues/359)
records the delivery. Wiki publication is not another application deployment.
Smooth globe #163 was the next separate workstream and is now delivered above;
#46 follows that completed delivery.

## Accepted TrackStan and primary Center release (historical)

Both <https://trackstan.xyz> and the retained workers.dev origin served
application `bc7c18224c4c07b8814a4e33f4b643ff0ccceba4` /
Worker `33866cbb-ad29-4361-af0c-ce0842e18a26`.
Exact-main Validation `37489531400` and protected deployment
[37489710479](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/37489710479)
passed. The Worker published at `2026-10-06T15:43:11.173Z`; full production
smoke passed on workers.dev and separately on trackstan.xyz.

Checked #356 implements #354/#355. After a real squash-history conflict,
checked tree-neutral #358 preserved the complete accepted tree and normal
#357 promoted it. Exact-head push/PR checks and exact-main CI passed.
Private aircraft, photos, routes, curated/Starlink catalogs and marine
supplementation remain enabled. DNS, both origins, credentials, atomic
secrets-file deployment, serialization, KV/Cron/DO/VPC and data formats
are unchanged.

At `15:44:43.927Z-15:44:55.144Z`, normal Chrome 154.0.8037.98 used the
actual **REFRESH APP** action in a retained pre-rename tab. Heading, title
and manifest became TrackStan. Its complete Dark/metric/layer/filter/trail
preference value was unchanged. `livetrafficstan-history` remained version 2
and optional history settings remained absent. No historical rows were
seeded/validated, so this is not claimed as historical-row retention proof.
Root PWA identity/scope/start URL, controller and immutable icon paths stay
the same; old/new shells `0bd93ec3ceafe422df41` /
`a7c0db79c7670bd4e957` coexist through the normal two-generation handover.
Existing OS launcher labels may refresh on their own schedule.

Eight actual production layouts cover both themes at 1280x900, 390x844,
390x568 and 315x517: 280x88 px header, unchanged 70 px mobile dock, Center
outside menus, narrow target at least 51.8x56 px and desktop target
62x52.8 px. Real vector tiles and rendered vessels remain with one retained
canvas, no horizontal overflow and no runtime exception.
Native fetch/WebSocket/clock were not replaced. The short browser window
received two aircraft `503` responses with the new release header and showed
truthful PARTIAL status. Both full HTTP/provider smokes passed; this does
not claim uninterrupted aircraft availability or newly repeat prior imagery
and orbital observations.

Separate native-browser public-coordinate fixtures on the identical local
candidate passed startup/later grants, prompt/denied fallback, rounded Home,
no continuous recentering, keyboard and touch Center, and manual-view fencing.
Center reuses session Home without a new acquisition. Permission belongs
to each origin; Settings retains explicit Use location/retry. No production
geolocation mechanism or provider/camera scheduler changed.

![Released TrackStan desktop Light and primary Center](https://github.com/user-attachments/assets/c746e50e-a12a-4241-b4ce-84a5b5a66f2d)

![Released TrackStan narrow Dark and unchanged-height dock](https://github.com/user-attachments/assets/ea70098d-eaf2-498e-ab33-5bb8bca30ff8)

Immediate compatible fallback is the domain application
`2fffb5a1556f883a014ce88ec8f721e76424671e` /
`d4800a30-8303-4180-b591-c744aef9668b`. Preserve the Custom Domain, all enabled
inputs and installed-app/saved-data identities. No optional destructive
rollback drill was added for unchanged provider/state contracts.
Canonical docs and the [#354 receipt](https://github.com/vasilyevstan/LiveTrafficStan/issues/354)
record the behavior and delivery; later Wiki/docs publications are not
another application deployment.

## Accepted domain activation (historical)

<https://trackstan.xyz> and the retained
<https://livetrafficstan.syntal.workers.dev> served application
`2fffb5a1556f883a014ce88ec8f721e76424671e`. Exact-main Validation
`37392198111` passed; protected deployment
[37417266192](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/37417266192)
installed Worker `d4800a30-8303-4180-b591-c744aef9668b` and published the
Custom Domain at `2026-10-06T05:11:53Z`. Full exact-release smoke passed on
both origins, with every existing private-aircraft/photo/route/orbital/
Starlink/marine setting retained. Later documentation-only commits do not
replace that running source.

After the owner removed both parking A records, both assigned authoritative
servers returned NOERROR with no apex A/AAAA/CNAME at `05:10:08Z`. Following
deployment, authoritative, Cloudflare and Google resolvers returned managed
apex addresses. HTTPS returned `200` with valid certificate verification;
normal Chrome 154.0.8037.98 accepted the trackstan.xyz / WE1 certificate
and negotiated QUIC.

Actual new-origin browser acceptance at `05:12:51Z-05:14:45Z` used native
fetch/WebSocket/clock, without response fixtures or security/header overrides:

- one vector map; 30 initial Tallinn vessels, later 56 vessels and three
  aircraft in the photo view;
- `/api/marine/stream` and Digitraffic `/mqtt` both returned `101` with
  `Origin: https://trackstan.xyz`;
- BALTIC WHALE / IMO `9354454` loaded same-origin metadata and its attributed
  960x640 Commons image;
- PH-BHH / ICAO24 `485342` / KLM192 loaded its actual 200x133 Planespotters
  image, with Netherlands country, exact aircraft metadata and route context;
- both orbital APIs returned `200` and the exact release header. Terra,
  Hubble image/purpose, unreviewed fallback and Starlink service context rendered;
- one canvas remained, with no runtime exceptions. Initial aircraft `503`
  recovered through the unchanged lifecycle; later aircraft `200` and real
  aircraft were observed. Uninterrupted provider availability is not claimed.

No aircraft photo binary or selected-aircraft photo screenshot was saved.
Application assets/providers, KV, Cron, Durable Objects, VPC, atomic secret
delivery and history schema are unchanged. No optional duplicate rollback
drill was added for origin-only activation. The accepted compatible fallback
remains the flag release below, `99baed2d...` /
`aa62b10d-03d6-40d4-bdd2-2cdd2dacaeff`. A Worker rollback does not remove the
Custom Domain; preserve it and the enabled inputs.

Registration stays at GoDaddy. There is no `www` binding, redirect, paid
upgrade or new Worker. Origin-local preferences, permissions, installed apps
and private history do not migrate automatically. Visible TrackStan branding
was separate from domain activation and is now recorded above.

### Earlier partial deployment and resolved access blocker

Domain deployment
[37390093186](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/37390093186)
partially updated workers.dev and Cron to `9de023048387c411ae9dc54f4ba9b4f8d2bc9066`
but failed the Custom Domain trigger
with **100117: externally managed DNS records**. A separate full exact-release
smoke passed afterward at workers.dev. The failed trigger phase did not print
the new Worker version ID; do not assign the prior version ID to this source.
Application assets, provider inputs and state contracts are unchanged.

Checked parking-only preparation #347/#348 then encountered the actual
DNS-access boundary. Protected run `37392303605` failed DNS GET with HTTP 403 at
`2026-10-06T00:07:39Z`, before any DELETE. No DNS record changed. Credentials
were neither extracted nor broadened. Blocker
[#350](https://github.com/vasilyevstan/LiveTrafficStan/issues/350) records the
smallest owner action, now completed: remove only the two known apex parking
A records in Cloudflare. The denied cleanup was not rerun. #350 is resolved
by the confirmed record removal and successful binding, not a claim that
token permissions changed. This was never a personal-approval gate for CLI work.

## Accepted aircraft-flag release (#341/#342)

- URL: <https://livetrafficstan.syntal.workers.dev>
- Application: `99baed2dece100f9066f31fecb215df26e781911`, #341/#342.
- Exact-main Validation: `37385967766`, passed.
- Deployment: [37386217568](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/37386217568).
- Worker: `aa62b10d-03d6-40d4-bdd2-2cdd2dacaeff`.
- Full exact-release smoke: `2026-10-05T23:03:57.186Z`.
- Private aircraft, photos, routes, curated/Starlink and all three AIS services
  remain enabled, with unchanged KV/Cron, VPC, secrets and history schema.

This adds aircraft registration-allocation flags using the existing 226
reviewed country rasters; all 192 aircraft allocations were already covered.
No new image, request, dependency or provider work. Vessel flags and normal
marker picking remain unchanged.

[Actual production evidence](https://github.com/vasilyevstan/LiveTrafficStan/pull/342#issuecomment-6005079795)
at `23:05:21Z-23:06:05Z` used normal Chrome with native fetch, WebSocket and
clock: 11 aircraft, 11 matching Netherlands/UK badges, and native selection of
G-JZBE / `407181` / EXS75NE showing United Kingdom and a live age of 1.806 s.
One intermediate aircraft `503` was followed by `200` through the unchanged
client lifecycle; uninterrupted provider availability is not claimed.
One canvas, 226 shared flag images, no extra flag requests or browser errors.
No aircraft photo binary or selected-aircraft photo screenshot was saved.

Local deterministic Light/Dark, narrow DPR 1/2, native touch, selection,
stale/stopped, rotation/pitch, clustering and expiry evidence is linked on
[#341](https://github.com/vasilyevstan/LiveTrafficStan/pull/341#issuecomment-6004900618).
Required local gates passed 1,162 tests in 145 files; these fixtures are
separate from real provider coverage and are not physical-device certification.

At that release, compatible rollback was the previously verified imagery application
`de9d8603bebe1797a1b57cd0b9f99fe343858f8b` /
`90338910-c837-46a5-9f55-c4eb513dd885`. No provider/state migration or optional
repeat rollback drill was added. This remains the actual flag-release receipt,
not a claim that later operations commits redeployed that exact version.
Canonical docs #343 are published and #340 is closed. The later domain
activation under #334 and later naming/Center release are recorded above.

## Identity photos and orbital context predecessor (#332/#333)

- URL: <https://livetrafficstan.syntal.workers.dev>
- Application: `de9d8603bebe1797a1b57cd0b9f99fe343858f8b`, #332/#333.
- Exact-main Validation: `37351007615`, passed.
- Final deployment: [37355581014](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/37355581014).
- Worker: `90338910-c837-46a5-9f55-c4eb513dd885`.
- Final smoke: `2026-10-05T18:24:26.553Z`.
- Private aircraft, photos, routes, curated/Starlink and all three AIS services
  remain enabled. No new binding, credential, paid service or history schema.

| Stage | Source | Worker | Run |
| --- | --- | --- | --- |
| Initial activation | `de9d8603...` | `86ac6bf7-fabc-45dd-98fb-7799454563c3` | `37351156520` |
| Compatible rollback/verification | `65eb71ba...` | `5c6538ce-7fde-44ac-b288-e005f8d3d67b` | `37354059156`, attempt 2 |
| Final restoration | `de9d8603...` | `90338910-c837-46a5-9f55-c4eb513dd885` | `37355581014` |

Rollback attempt 1 actually switched 100% of traffic at `18:11:55.872Z`, but
its immediate Starlink release-SHA check failed. Later read-only responses
from curated and both Starlink schemas matched the target; unchanged attempt 2
passed full smoke while reselecting that already-active target. The first
response's precise cause was not established. No assertion or protection was
weakened; the failure remains recorded rather than relabeled.

[Actual production imagery/context evidence](https://github.com/vasilyevstan/LiveTrafficStan/pull/333#issuecomment-6001037124)
includes real non-bundled BALTIC WHALE (960x640), normal Chrome's real CS-TJN
aircraft image (200x134), actual Terra/Hubble/unreviewed/Starlink context, and
native complete-image/rights/Close checks at 390x844/568. Both orbital channels
share one corner credit. Final map/context interactions kept one canvas and
one socket per marine path. An earlier headless aircraft-photo CORS failure
was not reproduced by normal Chrome; no fake headers, proxy or binary
rehosting was used. Physical-device certification is not claimed.

The enabled-marine predecessor above was this imagery release's compatible
rollback. The newer aircraft-flag release retains these unchanged contracts
and reuses the accepted imagery/orbital evidence.

## Complementary marine predecessor (#325/#326)

- URL: <https://livetrafficstan.syntal.workers.dev>
- Application source: `65eb71bad7b873c7980096f6e92a477e76fd6102`
- Exact-main Validation: `37247107520`, passed
- Final deployment: [37247800498](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/37247800498)
- Running Worker: `5c6538ce-7fde-44ac-b288-e005f8d3d67b`
- Scope: #325 implementation, #326 checked release; Digitraffic plus AISStream
  and Open Waters. Existing private aircraft, photos, routes, orbital/Starlink,
  KV and Cron settings remain enabled.
- Final smoke: passed at `2026-10-05T00:31:43.586Z`.

Every rollout stage used the same checked application source:

| Stage | Marine | Cloudflare version | Successful run |
| --- | --- | --- | --- |
| Compatible baseline | Disabled | `9091ba27-073f-4bb5-acbb-f2ebe395525d` | [37247238771](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/37247238771) |
| Initial activation | Enabled | `c50727bb-a105-400e-8a79-9904f5a311fc` | [37247433054](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/37247433054) |
| Actual prior-version rollback | Disabled | `9091ba27-073f-4bb5-acbb-f2ebe395525d` | [37247681663](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/37247681663) |
| Final restoration | Enabled | `5c6538ce-7fde-44ac-b288-e005f8d3d67b` | [37247800498](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/37247800498) |

Rollback restored the recorded version to 100% of traffic and passed
exact-build smoke with target orbital/Cron state preserved. Independent
requests confirmed the disabled marine `404`, `no-store` and exact release
before activation and after rollback. This updated-code disabled version was
that release's database-version-2-compatible rollback, not an old history reader
or deletion of user data. Required secrets are deployed atomically.

The actual Cloudflare source check at `00:27:34Z-00:28:19Z` authenticated both
protected upstreams and received 45 acknowledged snapshots / 1,989,085 decoded
bytes. First useful data arrived in 1.504 seconds; the last Baltic snapshot
contained 63 distinct vessels (seven AISStream, 56 Open Waters), including one
reported yacht at least 8 m. The oldest position was 594.695 seconds.

[Final rendered production evidence and screenshots](https://github.com/vasilyevstan/LiveTrafficStan/pull/326#issuecomment-5986155527)
at `00:33:02Z-00:35:12Z` used native traffic and clock in Chrome 154:

| View | Rendered vessels | Position owners | Eligible reported yachts in view |
| --- | ---: | --- | ---: |
| Tallinn | 30 | 27 Digitraffic, 3 Open Waters | 2 |
| Southern Baltic | 13 | 13 Open Waters | 0 in this later window |
| Rotterdam | 792 | 63 AISStream, 729 Open Waters | 143 |

Both supplementary sources were live in each snapshot, including where fusion
selected another source's position. One map, real vector tiles, exact-ID
deduplication, visible credits, selected stopped 10 m TALISMAN, both themes,
cold-reconnect retention and native search/Clear passed. Mobile Chrome
emulation at 390x568 and 315x517 had no horizontal overflow; native touch pan
worked and no uncaught browser exception occurred. This is not physical
iOS/Android certification or guaranteed coverage of a particular vessel.

#296 retains the unproved original Tallinn/Gulf Class B type/dimension
observation. No raw AIS archive, paid fallback, invented provider-permission
gate or repeated unchanged-source review was added. Later documentation
commits identify these receipts but do not deploy another application.

## Yacht/flags and aircraft-recovery predecessor (#316/#319)

- URL: <https://livetrafficstan.syntal.workers.dev>
- Application source: `1afa175d8bb6b3f0636c2a02576cc82a35ced373`
- Exact-main Validation: `37204522573`, passed
- Canonical deployment: [37214110439](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/37214110439)
- Running Worker: `cb5b199b-5fc9-46f4-b7d8-f816928eae5f`
- Scope: #313 yacht filtering, #314 MMSI-country flags, #315 ancestry, #316 release
- Production smoke: passed at `2026-10-04T15:45:14.901Z`; recurrence-window,
  final same-boot guest and private-route checks also passed
- Application/relay code, build inputs, KV, Cron and provider boundaries:
  unchanged; only optional guest DNF metadata prefetch was disabled
- Preceding installed version: `e2b2afaa...` / `816506f7...`
- Earlier accepted rollback target: `0972ba8d24ba96e18627b13b252e6ac7c5473f10` /
  `a22bfa09-03fa-40cd-ac76-3915e0e52eea`

[Actual production ship proof](https://github.com/vasilyevstan/LiveTrafficStan/pull/316#issuecomment-5980143455)
at `12:51:36.993Z-12:51:41.713Z` used a fresh Chrome 154 context with native
fetch, WebSocket and clock. It observed 35 supplied vessels, 33 rendered
country flags and real stopped 16 m pleasure craft SINILIND (`276014100`).
Native hull selection exposed the matching Estonia (EE) text. One canvas,
226 bundled flag images, zero flag requests and zero browser errors remained.
The local fixture receipts separately prove exclusions, expiry, both themes,
narrow layouts, touch and lifecycle behavior; they are not physical-device or
live coverage evidence.

The original ship deployment `37203064394` failed aircraft smoke and remains a
failed historical run. The later
[#174 native guest diagnosis](https://github.com/vasilyevstan/LiveTrafficStan/issues/174#issuecomment-5980728396)
found `dnf makecache --timer` starting at 09:40 and fetching 184 MB of metadata
before the 09:45 telemetry gap and sustained CPU plateau. Retained system logs
also record earlier DNF OOM kills; there is no terminal OOM record for the last
stall. The 1 GB shape has only 498 MiB usable RAM after its 448 MiB crash
reservation. Assigned IPv6 and console silence were not treated as a proven
network diagnosis.

One controlled SOFTRESET recovered evidence access, not a claimed fix. At
15:32:35, only `dnf-makecache.timer` was disabled. Security agents, package
upgrades, kdump, swap, networking, secrets, release code and admission were
preserved. A private request returned four aircraft and HTTP 200 at 15:35.
One controlled relay-service restart at 15:40:57 retained the same boot,
active Tunnel and exact persisted admission deadline. Canonical activation
then passed with unchanged inputs. All eleven infrastructure inventory groups
matched. No second VM reboot, paid capacity, provider fallback or weakened
smoke was used.

Provider-free observation finished at 16:21, beyond the former 16:15:33 timer
deadline. Eleven consecutive five-minute memory maxima from 15:30 through
16:20 ranged from 49.21% to 54.02%, with fresh reporting and no gap.
The final guest check at 16:24:56 retained the same boot, disabled/inactive
timer, inactive metadata service with no recorded start, active
relay/Tunnel/kdump, unchanged crash reservation and exact relay source.
It reported zero automatic service restarts, 240 MiB available memory and
zero OOM kills, with a complete successful footer.

One post-window production request at 16:23:44-16:23:45 returned two aircraft,
716 bytes and HTTP 200 in 732 ms, with the exact running release, no-store,
no CORS allowance and no Retry-After. No retry was needed. These complete
bounded operational acceptance for #174/#311/#312, not a guarantee of future
cloud availability. Their documentation/Wiki publication is recorded in the
single #174 recovery checkpoint. #296 stays separate for Class B/ANTARES
coverage. See the
[canonical relay maintenance and rollback procedure](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/oci-aircraft-relay.md#memory-safe-package-maintenance).
Documentation commits do not deploy another Worker.

## Atlas predecessor (#307)

- URL: <https://livetrafficstan.syntal.workers.dev>
- Application source:
  [`0972ba8d`](https://github.com/vasilyevstan/LiveTrafficStan/commit/0972ba8d24ba96e18627b13b252e6ac7c5473f10)
- Canonical deployment and smoke:
  [37187599808, attempt 2](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/37187599808)
- Cloudflare version:
  `a22bfa09-03fa-40cd-ac76-3915e0e52eea`
- Build inputs: `application`, `oci-private-relay`, aircraft photos `true`,
  plausible routes `true`, orbital catalog `true`, Starlink catalog `true`
- Orbital KV namespace: `59178d55418247c4bab473b52a5dc07d`
- Orbital Cron: `17 */2 * * *`
- Schema-2 bootstrap: `curated-2026-09-30-v1`, 462 records
  (`369 PAY`, `91 R/B`, `2 DEB`), 239,460 bytes, canonical digest
  `5cb57fdeaa99dc585dc6c16e1548aa6e5bd05217f23b28c6ae205b96ee70bde6`,
  file SHA-256
  `9716c21b171085c66f48f57396aec745917e7f30211dc48f4f4f94d3687d6159`
- Orbital enrichment: manifest `2026-09-29-v1`, two exact-NORAD records,
  two immutable NASA JPEGs, `95,457` total bytes
- Starlink schema 2:
  `starlink-shell-balanced-2026-10-02-v1`, 512 records,
  `128/128/128/128` shell quotas, 254,275 bytes, digest
  `56db2f4d7ea342fa8b1e74f4e2f6567d1f6d416caedeefc021eed3d8a04b71c2`
- Retained Starlink schema 1: `starlink-2026-10-02-v1`, 150 records from the
  same validated population of 11,125, digest
  `16233efe565c8f07f079ae4ad321219ae756931679d167fb2a3f2f52bf5a81d4`
- Vessel photos: `2026-10-02-v1`, eight exact IMO entries, 951,872 bytes
- Coordinated delivery:
  [#305](https://github.com/vasilyevstan/LiveTrafficStan/pull/305) atlas map,
  [#306](https://github.com/vasilyevstan/LiveTrafficStan/pull/306) ancestry,
  and [#307](https://github.com/vasilyevstan/LiveTrafficStan/pull/307) release;
  the #300 compact interface and #275 Starlink behavior are unchanged
- Relay release: `18082a1e78d5bb9b0c2565f1fe82ae675e1cc9a8`
- Retained relay rollback release:
  `1f9a2fd322f141fe761d3bf00113e1ab60526e6c`

Exact-main Validation `37187440710` and canonical deployment passed 991 tests
in 130 files; full smoke passed at `2026-10-04T08:43:41.594Z`.
[Actual production acceptance and screenshots](https://github.com/vasilyevstan/LiveTrafficStan/pull/307#issuecomment-5978336335)
cover both atlas palettes, eight layouts, 87 initial rendered vector-source
features, real traffic, selection, focus/touch, orbital discovery and HISTORY.
The 280x88 card, right rail and mobile dock remain unchanged. There were zero
recorded runtime/console errors; a later aircraft `503` is not hidden.

Ordinary retained-cache navigation upgraded `index-KqCAW4Ds.js` to
`index-BRvLbc4q.js` while intentionally retaining `index-B5IN6iN9.css`.
Old shell `84e5a30fc6fce373d145` remained alongside
`068c4381a2493276f835`; service-worker control and the normal update notice
were retained without clearing storage or disabling cache. This is Chrome
emulation, not physical Safari/iOS/Android evidence.

Attempt 1 deployed Worker `55c50d94-364f-45a6-bfcc-5c05d7d0197a` before
private-aircraft smoke returned `502`. The earlier predecessor baseline had
been healthy. One no-retry, fresh-ETag-fenced diagnostic reboot returned the
recorded relay to `RUNNING` at `08:35:53.431Z`; the first later probe returned
six aircraft at `08:40:59.167Z`. Eleven fresh before/after resource hashes
matched. The same failed job passed on attempt 2 with unchanged source/inputs.
[The #174 recurrence record](https://github.com/vasilyevstan/LiveTrafficStan/issues/174#issuecomment-5978306226)
is recovery evidence, not a permanent diagnosis.

The previous accepted application/rollback target is
`8117859518155f77e9413fa0d86902a3b371da9e` /
`79f74a36-f1a6-4e1b-b41a-1314a3e92a76`, not the transient failed-attempt
Worker. Use the existing protected rollback workflow for an evidenced
regression. No new rollback drill is claimed. Later documentation-only main
commits do not redeploy or replace the running application.

## Floating-header predecessor (#300)

Exact-main Validation `37163497963` and deployment both passed 973 tests in
129 files. Full smoke completed at `2026-10-04T00:13:26.611Z`. The real
predecessor baseline already showed aircraft-only `502` before deployment.
Attempt 1 encountered that recurrence; one fresh-ETag-fenced exact-instance
diagnostic reboot restored valid aircraft JSON at `00:12:34.414Z`. All eleven
before/after resource hashes and cost configuration matched. The same job
passed on attempt 2 with unchanged source and inputs.
[The #174 recovery record](https://github.com/vasilyevstan/LiveTrafficStan/issues/174#issuecomment-5974933051)
is not a durable repair or a UI regression.

[Real production UI acceptance and screenshots](https://github.com/vasilyevstan/LiveTrafficStan/pull/300#issuecomment-5974937301)
ran at `00:15:09.566Z-00:15:49.187Z`. Both themes measured a 280x88 px
floating card, with 16 px desktop / 12 px mobile insets. The 76x335 px right
rail starts at y=16; inward panels, one 44 px Settings input and the 70 px
mobile dock remain. The selected final row fits a 145 px body at 315x517, or
a 121 px body under the 844-layout/517-visual mismatch. HISTORY and native
focus remain reachable. The map rendered 49 vector-source features and two
real aircraft, with one request per catalog and no recorded browser errors.
Physical mobile/Safari coverage is not claimed.

Normal retained-cache navigation loaded `index-KqCAW4Ds.js` and
`index-B5IN6iN9.css`, installing shell `84e5a30fc6fce373d145` while preserving
service-worker control, the predecessor cache and normal update notice.
Storage was not cleared and caching was not disabled.

That release's accepted predecessor was
`cd05a38f7c2f130629e961cb4a56fc67d9c42a44` /
`89313ed1-b31a-467d-86b5-4cf8d558af9c`, not a later docs-only main commit.
The existing protected rollback workflow used the same flags; no migration
or provider-state reset was needed. That release did not claim a new rollback
rehearsal for unchanged backend/provider contracts. The following Starlink
publication and rollback records remain historical evidence.

That #291 predecessor passed deployment `37152238178` attempt 2 at
`2026-10-03T20:55:36.196Z`. Its 56/104/120 px bar and independent recovery are
retained [historical evidence](https://github.com/vasilyevstan/LiveTrafficStan/pull/291#issuecomment-5973461428);
its own predecessor was #288's `2d11e3e...` / `ce0dffd2...`.

The ordinary `2026-10-03T14:17Z` event published one aligned fresh Starlink
150/512-record KV generation at `14:17:23.055Z`, with GP retrieval
`14:17:20.296Z` and SATCAT retrieval `14:17:23.055Z`. Schema-1 digest is
`1e570978cdc4854651c1dd5256882273040b8c0980964a0b4307d7b509567c44`;
schema-2 digest is
`cebc2fd1dfe8b58e6dce30ca15dfa1ec0e327d7e1272d2f79690116a6a41356b`.
Complete record/digest validation and all ten negotiation/ETag cases passed.

Protected predecessor rollback
[37129586003](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/37129586003)
passed for application `bba0bf4f7a69939e3c07fbeb24470fa959f6f20a` / Worker
`146e74df-c960-4a41-bc0c-6d5b9fa0d660`. Exact restoration
[37129687283](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/37129687283)
returned `d565b562...` / `e9e473d1-fac5-4594-b62b-7ba68573efeb` and passed
full smoke. Both fresh KV bodies, digests, ETags, and publication clocks were
unchanged at `14:30:12.614Z`; no namespace, cadence, or secret reset occurred.

[Exact-production Chrome 154.0.8037.95 evidence and screenshots](https://github.com/vasilyevstan/LiveTrafficStan/pull/275#issuecomment-5970127249)
prove the 512-record lifecycle and mobile reachability with no response
fixtures. Physical iOS/Android evidence remains unavailable. That compact
controls milestone did not complete #276. The first refresh #282 was too
subtle, #288 supplied the structural correction, and #291 then moved the
buttons right and reduced the bar. #295/#300 removed the full-width bar after
the user's explicit follow-up, retaining the buttons and Settings navigation.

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

Historical curated-release Chrome `154.0.8037.59` acceptance passed 27/27 checks:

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

The predecessor #267 release passed protected validation run `36996187462` with
127 test files / 950 tests and every required static-data/build/deployment
gate. Exact production acceptance then proved:

- **Resume live** returned a retained paused view from zoom `5.6` to
  `8.9776297284`, rendered four aircraft and 28 ships, and made one `34 NM`
  request;
- 27 current production vessels retained monotonic visible size from 60 m /
  22.97 CSS px through a 126 m tug / 29.08 px and 193 m passenger ship /
  35.29 px to 213 m / 37.14 px;
- all eight exact-IMO assets and both unavailable states passed without an
  external image-provider request;
- STARLINK made zero request before enable and exactly one same-origin `200`
  afterward, zero browser CelesTrak requests, exposed all 150 rows across eight
  pages, retained one canvas and one active physical orbital worker, restored
  theme state, and passed trusted mobile touch without diagnostics.

The ordinary `2026-10-02T12:17Z` Cron preceded the Starlink row's exact
`20:40:03Z` boundary. A route observation at `12:17:59.818Z` retained the
identical bootstrap source, retrieval/publication times, population 11,125,
sample 150, canonical digest, and weak ETag.

The first eligible ordinary `22:17Z` Cron succeeded without a workflow
dispatch, manual scheduler call, or manual provider acquisition. Attempt 1
requested the read-only route at `22:17:59.998669Z`, 1.331 ms before the
observer's nominal `22:18Z` target, completed after the target, and still
served bootstrap. Attempt 2 at `22:19:00.327863Z` returned HTTP 200,
`source=kv`, and release `bba0bf4f...`; GP retrieval was
`22:18:01.730Z`, SATCAT retrieval/publication was `22:18:02.211Z`, and the
response was served at `22:19:00.626Z`. It retained population 11,125 and
sample 150 while advancing digest/weak ETag to
`3cd7476fd7d42aed1772a85d4f81c27322c73b088bf58ff217e39454f425f0d7`.
A bounded provider-contract review found no cadence, lock/backoff, complete-pair,
last-good, one-final-write, route-identity, privacy, or failure-isolation
blocker.

Deployment attempt 1 (`36996396517`) encountered the independent OCI
aircraft-path `502`; one documented diagnostic reboot restored real JSON.
Attempt 2 (`36997137283`) encountered a separate transient AWC METAR `504`.
Attempt 3 (`36997443034`) passed unchanged. Rollback
`36998162009` restored predecessor source/version and target-aware smoke;
restoration `36998245095` returned exact current main and full smoke.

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

The October 1 map follow-up retained that source/version as its byte-exact
rollback target. Its deployment attempt 1 published version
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
