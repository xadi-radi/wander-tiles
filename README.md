# Wander Place Tiles

Published PMTiles for Wander's worldwide place boundaries and test-path areas.
Every archive is generated in one step from the master coastline in `xadi-radi/wander-2.0`
and replaced in a single commit on each publish.

## Data Sources & Licences

- **Worldwide coastlines, countries, regions, continents, physical areas, marine areas, lakes, and towns:**
  [Natural Earth](https://www.naturalearthdata.com/) v5.1.2 — **Public Domain** (no restrictions).
- **English labels:** the saved `scripts/build-places/wikidata-labels.json` from
  [Wikidata](https://www.wikidata.org/) — **CC0**. No new naming sources are fetched during verification.

Natural Earth describes physical and marine areas as roughly accurate, not intended
for calculations. This name audit checks labels, not geographic accuracy.

## Shared name verification

The build and check use `scripts/build-places/place_names.py` and its
`type-words.json`. Removing an extra type word also removes exposed edge joiners
(`of`, `of the`, `and`); it does not remove interior joiners or alter names when
both sources contain the type word. The check computes expected names from the
saved Wikidata labels, and independently compares each stored `nameWikidata`
against the saved label for its Wikidata ID, including authored test-path places.
Missing labels are represented by `null`. Both `nameIssueCount` and
`wikidataNameMismatchCount` must be zero; either causes a nonzero exit.

Run fast rules with `python3 scripts/build-places/test_places.py --unit-only`.
For a JSON list of stored sample records, run:

```sh
python3 scripts/build-places/test_places.py --names-sample /tmp/sample.json --report-out /tmp/name-report.json
```

This uses the same name audit as worldwide verification, without requiring
PMTiles or network access. Sample checks do not prove published tile landing
names or worldwide coverage. The follow-up changes no browser code or served
assets (zero extra player download bytes); later rebuilds may shorten name
strings and retain source labels, so exact archive size changes require a rebuild.

## Layout

- `tiles.json` — index of all PMTiles archives, their zoom ranges, bounds, sizes, and licences.
- `*.pmtiles` — vector tile archives (`places` layer), each under 100 MB, served with HTTP Range requests and CORS.
- `test-report.json` — worldwide verification report for the published build.