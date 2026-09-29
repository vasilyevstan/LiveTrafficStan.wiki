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
  [`cea3a1f`](https://github.com/vasilyevstan/LiveTrafficStan/commit/cea3a1f553266a0c4d21e90506904aed6f484887);
- Cloudflare version:
  `2fe26151-d18e-4994-a147-887014d84af0`;
- deployed `index.html` SHA-256:
  `3659dd113e455927925249031198690aae082216ae9e348ba45831bcd3f6d566`;
- primary ORBITS/status deployment:
  [36589814477](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/36589814477).

The public `X-LiveTrafficStan-Release` response header identifies the running
application source.

The current deployment, full smoke, and fresh-profile browser acceptance
passed. A first same-source attempt exposed the recurrent OCI guest/network
outage; the existing VPC/Tunnel path recovered after a diagnostic reboot, and
a controlled relay-service restart plus post-restart exact smoke also passed.
The incident is closed in
[#174](https://github.com/vasilyevstan/LiveTrafficStan/issues/174). Marine,
orbital, weather, search, and static context remained independently available
throughout.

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
- activation catalog: schema `1`, 156 records, retrieval time
  `2026-09-28T18:45:06.958Z`, digest
  `2cbe00a3285c7bdfd80fe07661b6a14b48279d0629e44c026c6306bb20453d5b`;
- semantic validator:
  `W/"2cbe00a3285c7bdfd80fe07661b6a14b48279d0629e44c026c6306bb20453d5b"`.

The updater admits at most one ordinary start every two hours, performs no
immediate retry loop, preserves the last complete snapshot on failure, and
never logs provider payloads or coordinate-bearing URLs. It sends no viewport,
Home, geolocation, selection, cookie, authorization, or incoming browser
header to CelesTrak.

The bundled snapshot is a deterministic release bootstrap. It is served only
when compatible KV data is unavailable; browser requests never trigger an
upstream refresh.

The final restoration installed its triggers at `2026-09-28T21:46:41Z`.
Public observations of the first eligible `22:17Z` schedule, from
`22:19:30Z` through `22:31:54Z`, remained on the exact validated bootstrap.
No compatible KV publication is claimed for that bounded window, and that
public evidence alone cannot distinguish delayed delivery from a failed
refresh. The feature remained available while
[#162](https://github.com/vasilyevstan/LiveTrafficStan/issues/162) retained
the first successful scheduled KV publication as an open criterion.

The expected schedule uses roughly twelve coordinator requests and at most
twelve successful KV writes per day, within the included Cloudflare
allowances. The feature does not enable a paid fallback.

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
