# Vessel Reference Photos

## Status

LiveTrafficStan uses eight reviewed bundled IMO pictures first, then loads
licensed Open Waters / Wikimedia Commons imagery for other reported IMO/MMSI
identities. Selection or stable fine-pointer hover starts bounded work;
startup, camera movement and HISTORY do not. No name or sister-ship search.

The historical bundled expansion was released in
[`bba0bf4f`](https://github.com/vasilyevstan/LiveTrafficStan/commit/bba0bf4f7a69939e3c07fbeb24470fa959f6f20a),
and remains included in the dynamic-imagery release
[`de9d8603`](https://github.com/vasilyevstan/LiveTrafficStan/commit/de9d8603bebe1797a1b57cd0b9f99fe343858f8b),
deployed by
[run 37355581014](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/37355581014)
as Cloudflare version `90338910-c837-46a5-9f55-c4eb513dd885`.
The [production receipt](https://github.com/vasilyevstan/LiveTrafficStan/pull/333#issuecomment-6001037124)
records actual non-bundled BALTIC WHALE imagery, native hover/cache reuse,
complete mobile pictures/credits and the compatible rollback/restoration.
See [Release Operations](Release-Operations) for the latest running application.
The later aircraft-flag release does not change this photo contract or its
accepted production evidence.

## Reviewed set

| IMO | Vessel | Wikidata | Fixed Commons revision | Author | License |
| --- | --- | --- | --- | --- | --- |
| `5352886` | Tarmo | [Q1530233](https://www.wikidata.org/wiki/Q1530233) | [1263937541](https://commons.wikimedia.org/w/index.php?title=File%3ATarmo_1963_IMO_5352886_Tallinn_14_July_2012.JPG&oldid=1263937541) | Pjotr Mahhonin | [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/) |
| `9214379` | Finlandia | [Q3022529](https://www.wikidata.org/wiki/Q3022529) | [1253024543](https://commons.wikimedia.org/w/index.php?title=File%3AFinlandia_Starboard_Side_Tallinn_24_April_2014.JPG&oldid=1253024543) | Pjotr Mahhonin | [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/) |
| `9237589` | Romantika | [Q2576348](https://www.wikidata.org/wiki/Q2576348) | [1019112070](https://commons.wikimedia.org/w/index.php?title=File%3ARomantika%2C_Stockholm%2C_2019_%2804%29.jpg&oldid=1019112070) | Bahnfrend | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) |
| `9281281` | Victoria I | [Q115464](https://www.wikidata.org/wiki/Q115464) | [1248176797](https://commons.wikimedia.org/w/index.php?title=File%3AVictoria_I_Tallinn.jpg&oldid=1248176797) | Kjet | [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/) |
| `9375654` | Viking XPRS | [Q2301456](https://www.wikidata.org/wiki/Q2301456) | [790437743](https://commons.wikimedia.org/w/index.php?title=File%3AViking_XPRS_arriving_at_Tallinn_2_July_2015.JPG&oldid=790437743) | Pjotr Mahhonin | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) |
| `9387085` | MSC Magnifica | [Q1881854](https://www.wikidata.org/wiki/Q1881854) | [1107507134](https://commons.wikimedia.org/w/index.php?title=File%3AMSC_Magnifica_at_Ocean_Cay_MSC_Marine_Reserve_%28March_12%2C_2024%29_01.jpg&oldid=1107507134) | Kiran891 | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) |
| `9773064` | Megastar | [Q23137888](https://www.wikidata.org/wiki/Q23137888) | [1215134198](https://commons.wikimedia.org/w/index.php?title=File%3AMegastar_departing_Tallinn_1_February_2017.jpg&oldid=1215134198) | Pjotr Mahhonin | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) |
| `9892690` | MyStar | [Q97203939](https://www.wikidata.org/wiki/Q97203939) | [1258843739](https://commons.wikimedia.org/w/index.php?title=File%3ATallink_MyStar_arriving_to_Port_of_Tallinn.png&oldid=1258843739) | KarlShipSpotting | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |

Each source was manually reviewed against the same IMO. The repository
manifest and co-located license record preserve the source revision, original
and reviewed-thumbnail metadata, exact credit, transformation, bundled
dimensions/bytes/SHA-256, and takedown procedure.

## Exact identity boundary

The bundled lookup requires a checksum-valid IMO and exact manifest key.
Dynamic lookup prefers that same valid reported IMO, otherwise an ordinary
nine-digit vessel MMSI. MMSI results explicitly warn about reassignment and
provider category matching. Neither path substitutes by:

- vessel name or callsign;
- destination or vessel type;
- class, sister ship, or generic category;
- fuzzy text or image similarity.

Bundled identity includes entity ID, IMO and manifest version; dynamic identity
includes entity ID, number kind and number, with revision guards. A-to-B-to-A
or MMSI-to-IMO changes cannot publish obsolete imagery. Missing usable identity,
HISTORY, search-only, marker-only and sub-dwell states make no photo request.
Touch selection supports the same bounded details path.

## Runtime, privacy, and caching

The browser loads a matched file from
`/vessel-photos/2026-10-02-v1/` only when selected live-vessel details render
or a fine-pointer hover remains stable for 500 ms. Bundled matches make no
external request. Other identities use `/api/vessel-photos/{number}` against
the fixed Open Waters media origin, with an eight-second/128 KiB Worker bound,
no credential/referrer/coordinate forwarding and no-store responses.

The ten-second client validates at most eight records, exact Commons image/
file origins, dimensions, artist and supported license. Images load directly
and anonymously without referrer. Completed success/empty metadata shares a
32-entry/one-hour tab cache across hover/details. In-flight promises are not
shared. Failures and partial responses are not cached; explicit Retry-After
is shared without automatic retry. The provider's empty 900-second incomplete
cache policy becomes unavailable, not false "no photo". No photo content enters
Web Storage, IndexedDB, KV, R2, history or the PWA shell.

The files are excluded from the Service Worker shell and served with
`Cache-Control: public, max-age=31536000, immutable`. Any source, rights,
transformation, or byte change requires a new manifest path. CI compares the
active version with the exact base commit and rejects mutation or reuse of a
published version.

## Presentation and attribution

A bundled photo card appears below the selected-ship heading and includes:

- descriptive alt text;
- author;
- link to the fixed Commons page revision;
- selected license link;
- the resize/metadata-removal notice;
- an explicit statement that the image is historical, not a live view or
  independent confirmation of the current AIS transmitter.

The repository's Apache-2.0 license does not relicense the photographs. The
seven CC BY-SA derivatives remain under their listed source version. MyStar is
CC0, but visible source credit is retained.

Dynamic cards retain the returned Commons file page, artist and supported
license, plus the reported number and historical/provider-match caveat.
At 390x844/568, images fit within the existing 200/128 px inspector after
native scrolling; source, license and Close remain reachable. This does not
enlarge or replace the mobile command dock.

After a stable fine-pointer hover, a compact map tooltip may show the same
matched asset with author, fixed Commons revision, selected license, exact IMO,
and historical-reference wording. MapLibre does not move keyboard focus into
the popup automatically. Pointer or focus can traverse the whole popup; Escape
dismisses it and returns focus to the map. Render-time exact-marker
revalidation removes stale moved, clustered, expired, filtered, or
identity-changed tooltips.

## Validation and release evidence

`npm run check:vessel-photos` is network-free. It validates exact IMO values,
source URL/file-title consistency, required review evidence, supported
licenses, exact credit, safe versioned paths, image signatures, dimensions,
byte counts, SHA-256, per-file/aggregate budgets, the license record, directory
inventory, and the one-year cache rule. Protected validation also enforces
historical immutability.

Historical bundled-only production acceptance verified:

- all eight exact matches rendered the correct current-generation image;
- missing/invalid IMO and valid-but-uncovered IMO showed distinct explanations
  and no substitute;
- A-to-B-to-A transitions never paired a selected title with the wrong hull;
- every asset returned HTTP 200, its declared image MIME, and exact one-year
  immutable caching;
- no external photo-provider request occurred;
- one MapLibre canvas remained;
- Close, source/license links, and map attribution remained reachable at
  1280x900, 390x844, and 390x568;
- no browser exception or console error occurred.
- stable tooltip hover made zero image request before 500 ms, then loaded the
  exact Finlandia 640x472 JPEG with HTTP 200 and `image/jpeg`;
- the tooltip preserved the fixed Commons revision, visible rights context,
  keyboard focus, pointer/focus traversal, Escape dismissal, and stale-marker
  cleanup;
- unmatched Gabriella showed no photo, one MapLibre canvas remained, and no
  external image-provider request or browser diagnostic occurred.

Current dynamic production acceptance loaded BALTIC WHALE's reported IMO
`9354454`, outside the bundled set: a 960x640 Commons image by Eduard47,
CC BY-SA 4.0, historically captioned ANNA SIRKKA. Stable hover made one metadata
request and selection reused it; touch displayed the complete image at
240x160 and 150x100 with no horizontal overflow or map pan during inspector
scrolling. A provider-number match is not independent AIS-transmitter proof.

## Takedown and limits

If identity or rights become disputed, remove only the affected entry and
asset under a new manifest version and deploy it. Do not replace it with
another hull or weaken matching. Validation permits a reduced manifest so
removal does not depend on finding a replacement.

The bundled manifest contains no yachts. AISStream and Open Waters add
best-effort Class B reception, and dynamic media lookup can use an ordinary
MMSI when a yacht has no valid IMO. This does not guarantee that Commons has
an image, that a receiver sees the yacht, or that a reassigned MMSI identifies
the current hull. Per-image artist and license requirements still apply;
reported-type and length filters remain unchanged.

Canonical repository record:
[docs/vessel-photo-evaluation.md](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/vessel-photo-evaluation.md).
