# Infrastructure and Hosting

LiveTrafficStan is a static-first React application served by one Cloudflare
module Worker. Most provider integrations run in the browser, while the Worker
owns the small set of same-origin boundaries required for production
reliability, privacy, or shared scheduling.

## Production topology

The production origin is:

<https://livetrafficstan.syntal.workers.dev>

The Worker serves:

- the built application assets;
- the fixed aircraft route
  `/api/aircraft/v2/point/{lat}/{lon}/{radiusNm}`;
- the fixed weather route `/api/weather/metar`;
- the fixed orbital route `/api/orbits/catalog`.

Production deployment is serialized and accepts only the exact current
`main` commit. Cloudflare credentials exist only in the protected
`production` environment. Pull requests and dry runs do not receive the
deployment secret.

Current production identity:

- application source:
  [`18082a1e`](https://github.com/vasilyevstan/LiveTrafficStan/commit/18082a1e78d5bb9b0c2565f1fe82ae675e1cc9a8);
- Cloudflare version:
  `fea1642f-8b45-4801-89ae-d2a9dca554a6`;
- deployed `index.html` SHA-256:
  `8f7da07d43d096de68adde373597d3f337ff46ec07557e429977cfa114bc16b1`;
- canonical production deployment:
  [36642794309](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/36642794309).

The public `X-LiveTrafficStan-Release` response header identifies the running
application source.

The current deployment, full smoke, and fresh-profile browser acceptance
passed. Relay source `18082a1e...` is active with `1f9a2fd...` retained as the
rollback target. The first exact-source orbital-enrichment deployment run
`36627068064` had already
published healthy application, orbital, weather, and enrichment assets but
found the recurrent aircraft-only relay `502`. A supported OCI diagnostic
reboot restored the unchanged VPC/Tunnel path to real aircraft JSON; no
application rollback, provider swap, secret change, or privacy change was
needed.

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
the bounded `visual` catalog through fixed GP and SATCAT URLs:

```text
Cloudflare Cron
  -> SQLite Durable Object cadence coordinator
  -> fixed CelesTrak GP and SATCAT requests
  -> complete validated schema-v1 snapshot
  -> one Workers KV publication
  -> GET /api/orbits/catalog
  -> browser propagation worker
```

Current production configuration:

- Cron: `17 */2 * * *`;
- Workers KV namespace:
  `59178d55418247c4bab473b52a5dc07d`;
- snapshot key: `orbital:catalog:v1`;
- Durable Object class: `OrbitalCatalogCoordinator`;
- catalog endpoint: `GET /api/orbits/catalog`;
- current bootstrap catalog: schema `1`, 156 records, retrieval time
  `2026-09-29T18:52:12.000Z`, digest
  `f6183329084286f4fbb5cdfcea16e827e751569e7d5919d9e8222eadf95f017d`;
- semantic validator:
  `W/"f6183329084286f4fbb5cdfcea16e827e751569e7d5919d9e8222eadf95f017d"`.

The updater admits at most one ordinary start every two hours, performs no
immediate retry loop, preserves the last complete snapshot on failure, and
never logs provider payloads or coordinate-bearing URLs. It sends no viewport,
Home, geolocation, selection, cookie, authorization, or incoming browser
header to CelesTrak.

The bundled snapshot is a deterministic release bootstrap. It is served only
when compatible KV data is unavailable; browser requests never trigger an
upstream refresh.

At `2026-09-29T20:31:40.271Z`, approximately 14 minutes after the next
`20:17Z` schedule, the public endpoint still served the complete validated
bootstrap above. No compatible KV publication is claimed, and that public
evidence alone cannot distinguish delayed delivery from a failed refresh. The
feature remains available while
[#162](https://github.com/vasilyevstan/LiveTrafficStan/issues/162) retained
the first successful scheduled KV publication as an open criterion.

The expected schedule uses roughly twelve coordinator requests and at most
twelve successful KV writes per day, within the included Cloudflare
allowances. The feature does not enable a paid fallback.

## Orbital enrichment static assets

Purpose context is compiled from manifest `2026-09-29-v1`; it adds no Worker,
KV, Durable Object, Cron, provider request, or retained state. The only two
images are immutable Static Assets:

- `/orbital-enrichment/2026-09-29-v1/norad-20580.jpg` — 46,716 bytes,
  SHA-256 `adcf73f7e244cfa5f2053b4e0e61d5399278b9f1832d030f3fda618d40cee78e`;
- `/orbital-enrichment/2026-09-29-v1/norad-25544.jpg` — 48,741 bytes,
  SHA-256 `19b0fc48542f8c543f01a85aced18aadb2bbc162ac8144741d22dd066a2a40f6`.

They remain outside the PWA shell. Selection fetches the exact same-origin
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

## Related pages

- [Architecture](Architecture)
- [Configuration](Configuration)
- [Orbital Tracking](Orbital-Tracking)
- [Data Providers, Licensing, and Attribution](Data-Providers-Licensing-and-Attribution)
- [Troubleshooting and Provider Failure Modes](Troubleshooting-and-Provider-Failure-Modes)
- [Release Operations](Release-Operations)
