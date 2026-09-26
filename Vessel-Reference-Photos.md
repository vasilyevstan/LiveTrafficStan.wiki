# Vessel Reference Photos

## Status

LiveTrafficStan production includes five bundled historical vessel reference
photos. They are selected only from the live vessel's checksum-valid exact
AIS-reported IMO and never through a runtime image search.

The released source is
[`86d8395`](https://github.com/vasilyevstan/LiveTrafficStan/commit/86d8395c61c1348d3de8e11a9d7b36ad4f6271cc),
deployed in
[run 36248272060](https://github.com/vasilyevstan/LiveTrafficStan/actions/runs/36248272060)
as Cloudflare version `d527f34f-29f8-446a-9499-bb0135c7d361`.

## Reviewed set

| IMO | Vessel | Wikidata | Fixed Commons revision | Author | License |
| --- | --- | --- | --- | --- | --- |
| `9214379` | Finlandia | [Q3022529](https://www.wikidata.org/wiki/Q3022529) | [1253024543](https://commons.wikimedia.org/w/index.php?title=File%3AFinlandia_Starboard_Side_Tallinn_24_April_2014.JPG&oldid=1253024543) | Pjotr Mahhonin | [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/) |
| `9281281` | Victoria I | [Q115464](https://www.wikidata.org/wiki/Q115464) | [1248176797](https://commons.wikimedia.org/w/index.php?title=File%3AVictoria_I_Tallinn.jpg&oldid=1248176797) | Kjet | [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/) |
| `9375654` | Viking XPRS | [Q2301456](https://www.wikidata.org/wiki/Q2301456) | [790437743](https://commons.wikimedia.org/w/index.php?title=File%3AViking_XPRS_arriving_at_Tallinn_2_July_2015.JPG&oldid=790437743) | Pjotr Mahhonin | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) |
| `9773064` | Megastar | [Q23137888](https://www.wikidata.org/wiki/Q23137888) | [1215134198](https://commons.wikimedia.org/w/index.php?title=File%3AMegastar_departing_Tallinn_1_February_2017.jpg&oldid=1215134198) | Pjotr Mahhonin | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) |
| `9892690` | MyStar | [Q97203939](https://www.wikidata.org/wiki/Q97203939) | [1258843739](https://commons.wikimedia.org/w/index.php?title=File%3ATallink_MyStar_arriving_to_Port_of_Tallinn.png&oldid=1258843739) | KarlShipSpotting | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |

Each source was manually reviewed against the same IMO. The repository
manifest and co-located license record preserve the source revision, original
and reviewed-thumbnail metadata, exact credit, transformation, bundled
dimensions/bytes/SHA-256, and takedown procedure.

## Exact identity boundary

The lookup accepts only a seven-digit IMO whose standard weighted checksum is
valid. It then requires an exact manifest key. It never falls back to:

- MMSI;
- vessel name or callsign;
- destination or vessel type;
- class, sister ship, or generic category;
- fuzzy text or image similarity.

The displayed identity is tagged with selected entity ID, exact IMO, and
manifest version. Switching A to B to A therefore cannot reuse a photo from an
older selection. Missing, invalid, unmatched, historical, hover-only, and
search-only vessels show no image.

## Runtime, privacy, and caching

The browser loads a matched file from
`/vessel-photos/2026-09-26-v1/` only when selected live-vessel details render.
There is no runtime request to Wikimedia, Wikidata, MarineTraffic,
VesselFinder, ShipSpotting, another gallery, an image API, or a
LiveTrafficStan proxy. No coordinates, AIS payload, photo URL, or image bytes
enter Web Storage, IndexedDB, KV, R2, or an application cache.

The files are excluded from the Service Worker shell and served with
`Cache-Control: public, max-age=31536000, immutable`. Any source, rights,
transformation, or byte change requires a new manifest path. CI compares the
active version with the exact base commit and rejects mutation or reuse of a
published version.

## Presentation and attribution

The photo card appears directly below the selected-ship heading and includes:

- descriptive alt text;
- author;
- link to the fixed Commons page revision;
- selected license link;
- the resize/metadata-removal notice;
- an explicit statement that the image is historical, not a live view or
  independent confirmation of the current AIS transmitter.

The repository's Apache-2.0 license does not relicense the photographs. The
four CC BY-SA derivatives remain under their listed source version. MyStar is
CC0, but visible source credit is retained.

## Validation and release evidence

`npm run check:vessel-photos` is network-free. It validates exact IMO values,
source URL/file-title consistency, required review evidence, supported
licenses, exact credit, safe versioned paths, image signatures, dimensions,
byte counts, SHA-256, per-file/aggregate budgets, the license record, directory
inventory, and the one-year cache rule. Protected validation also enforces
historical immutability.

Production acceptance verified:

- all five exact matches rendered the correct 640-pixel image;
- valid-unmatched IMO `8917601` and invalid IMO `8917602` showed no photo;
- A-to-B-to-A transitions never paired a selected title with the wrong hull;
- every asset returned HTTP 200, its declared image MIME, and exact one-year
  immutable caching;
- no external photo-provider request occurred;
- one MapLibre canvas remained;
- Close, source/license links, and map attribution remained reachable at
  1280x900, 390x844, and 390x568;
- no browser exception or console error occurred.

## Takedown and limits

If identity or rights become disputed, remove only the affected entry and
asset under a new manifest version and deploy it. Do not replace it with
another hull or weaken matching. Validation permits a reduced manifest so
removal does not depend on finding a replacement.

This initial set contains ferries, not yachts. Digitraffic publishes Class A
AIS only, and many yachts lack a stable IMO. Existing sailing/pleasure
silhouettes remain the general yacht presentation; a future real yacht photo
requires the same exact-IMO and file-specific rights evidence.

Canonical repository record:
[docs/vessel-photo-evaluation.md](https://github.com/vasilyevstan/LiveTrafficStan/blob/main/docs/vessel-photo-evaluation.md).
