# California crash data

Three public-domain-derived tables compiled from the California Crash Reporting
System (CCRS): surface-street junctions ranked by reported crashes; a separate,
unranked list of junctions with 1 to 9 reported crashes from the same places as the junction table; and
statewide totals by county and year.

Compiled and published by **The Accident Line**, San Francisco, California.
The firm was renamed on 2026-12-03; [CHANGELOG.md](CHANGELOG.md) records the
earlier name.

| File | Rows | Generated from | What it is |
|---|---|---|---|
| `data/california-junctions.csv` | 11,966 | CCRS retrieved 2026-12-17; 2016 to 2022 retrieved 2026-12-22 | One row per corner, per city, or per county outside any city, under every name the crash reports give the corner. Crashes, killed, injured, people listed with a serious injury, crashes involving a pedestrian or a bicycle, people killed and injured in those crashes, the pedestrians and cyclists themselves killed and injured, fatal crashes, crashes involving an injury or a death, crashes in each year from 2016, a coordinate, and what the location was checked against. |
| `data/california-junctions-under-10.csv` | 113,491 | the same files | Junctions with 1 to 9 reported crashes in 2023-2025, not ranked, with the same columns, from the same places: cities and unincorporated areas statewide. A junction outside any city has city `Unincorporated` and its county. |
| `data/california-junctions-older-names.csv` | 128,525 | v4.1.0, v5.0.0 and v6.0.0 of the two junction files | Every row of v4.1.0 or v5.0.0 whose name or number of crashes changed, and every other name a corner has in the reports, with the row it is counted in now. |
| `data/california-junctions-v3-to-v4.csv` | 91,448 | v3.2.0 and v4.0.0 of the two junction files | Every v3.2.0 row of both junction files, the v4.0.0 row it became, its crashes, and its rank and county rank in each version. |
| `data/california-crash-data.csv` | 174 | CCRS retrieved 2026-12-17 (`acs_*` columns: Census ACS 2020-2024 5-year, retrieved 2026-12-13) | One row per county per year. Crashes, killed, injured, pedestrian, bicycle and motorcycle involvement, and crashes involving an injury or a death; then sixteen U.S. Census Bureau commuting and household columns, one estimate per county repeated on each year's row. |

**v6.0.0 corrects the totals, first in San Diego.** A check of San Diego found corners that were missing or short of reports, and the causes were not only there. 3,551 corners are added. Reports that give a house or block number, or the wrong kind of street, now count at the corner they mean, within limits: 3,950 and 405 reports of 2023 to 2025. 680 rows were a second name for a corner with its own row, and are now part of it. The junction table goes from 11,693 to 11,966 rows and the under-10 file from 110,893 to 113,491. `second_source` has one new value, `city`, for 392 San Diego corners. The total of all crashes in a city, a county or the State does not change, and neither does the county table. See [CHANGELOG.md](CHANGELOG.md).

**v5.0.0 counts one corner once, under every name its reports give it.** Police reports write one corner many ways: with or without St or Ave, with the block, with the side of the road, with a route number. Earlier versions counted some of those spellings as corners of their own and left others out. 6,331 rows are now each made from two or more, 140,064 more reports are counted, and one list of spellings covers every year. The junction table goes from 8,661 to 11,693 rows and the under-10 file from 80,877 to 110,893. 1,946 pairs of streets with ten or more crash reports, left out before, were placed on the Census Bureau's street map and confirmed by a second source; the test is at https://theaccidentline.com/california-crash-data/methodology/#second-way. Rows are renamed and taken out, so `data/california-junctions-older-names.csv` says where each changed row of v4.1.0 went. Both files gain a column for each year from 2016 to 2022, people listed with a serious injury, and the street names in one style. People, pedestrian crashes and bicycle crashes are now counted from the report's own list where its totals and codes leave them out, in the county table too. The total of all crashes in a city, a county or the State does not change. See [CHANGELOG.md](CHANGELOG.md).

**The layout changed in v5.0.0.** The column names are now the first line of every CSV, and each file's notes are beside it in `<the file's name>-readme.txt`. `pandas.read_csv(path)` needs no other argument. Code written for earlier versions with `comment="#"` still works.

**v4.1.0 confirms more junctions, in two ways.** The two are counted apart in [CHANGELOG.md](CHANGELOG.md). San Jose police coordinates, written as degrees, minutes and seconds, are read in that format: 3 more ranked junctions and 464 more in the under-10 file. Junctions the State's files give no coordinate for are checked against OpenStreetMap: 795 more ranked junctions. **The rows that rest on the OpenStreetMap check are the ones whose `second_source` is `openstreetmap`.** Their latitude and longitude are the Census point; no OpenStreetMap coordinate is in any file. The junction table grows from 7,863 to 8,661 rows and the under-10 file from 80,413 to 80,877. No published junction moves, changes its name or leaves, and the county table does not change.

**v4.0.0 merges rows that name one corner: 274 more ranked junctions.** Two rows are one corner when they are in the same city and county, at the same published point, and name the same two roads once one leading N, S, E or W is set aside (`W Jackson St`, `Jackson St`). Rows whose directions differ are merged too; rows in two cities are not. A merged row keeps the name and point of its row with the most crashes and sums the counts. A check on the CCRS reports' own coordinates (no merge where two rows each carry 3 or more and their medians are more than 150 metres apart) blocked 0 of 2,789 groups; 5 groups were merged with a row that has no report coordinate, on the published point alone. The junction table grows from 7,589 to 7,863 rows and the under-10 file shrinks from 83,859 to 80,413. Ranks move, so `data/california-junctions-v3-to-v4.csv` maps every v3.2.0 row to its v4.0.0 row. No crash is added or removed and the county table does not change. See [CHANGELOG.md](CHANGELOG.md).

**v3.2.0 adds each junction's crashes by year to both junction files: `crashes_2023`, `crashes_2024` and `crashes_2025`.** They split `crashes` by the year of the CCRS Crashes file each crash was read from and add up to it in every row. All three tables are rebuilt on the CCRS files the State re-published, retrieved 2026-12-17: no row is added or removed and no junction moves; two junction crash counts and one under-10 count go up by one, and 23 county-table cells change by a few crashes. See [CHANGELOG.md](CHANGELOG.md) and [DATA-DICTIONARY.md](DATA-DICTIONARY.md).

**v3.1.0 adds one column to every table: `injury_or_fatal_crashes`,** crashes involving an injury or a death (`NumberInjured` or `NumberKilled` greater than 0). It counts crashes, as `fatal_crashes` does. It is computed from the same 2026-12-15 CCRS files as v3.0.0; no row is added or removed and every v3.0.0 value is unchanged. See [CHANGELOG.md](CHANGELOG.md) and [DATA-DICTIONARY.md](DATA-DICTIONARY.md).

**v3.0.0 rebuilds every table on the CCRS files retrieved 2026-12-15.** The State re-published its 2023 to 2026 files, so every count can move. No published junction moves: each keeps its location and takes its counts from the new files. The junction table grows from 7,585 to 7,589 rows and the under-10 file from 81,820 to 83,859; 2,031 of the under-10 additions pass under the current road-name library and are not new crashes. The partial year runs through November. See [CHANGELOG.md](CHANGELOG.md) for each reason and what is held back.

**v2.9.0 extends the under-10 file to the same places as the junction table.** `data/california-junctions-under-10.csv` gains 37,786 junctions with 1 to 9 reported crashes, 12,156 in cities outside the 193 read before v2.3.0 and 25,630 in unincorporated areas (city `Unincorporated`, placed by the county column), each confirmed by the same check as a ranked junction, with the county check for a junction outside any city. Every v2.6.1 row is unchanged; the file grows from 44,034 to 81,820 rows. The junction table and the county table are byte-identical to v2.8.0. See [CHANGELOG.md](CHANGELOG.md).

**v2.8.0 adds 38 junctions in the city of Riverside under a named exception to the location check.** Riverside's crash reports place many junctions at one of two points, the second a rotation of the first by about 0.67 degrees, a median of 138 metres away. Where that second point carries the crash reports' median location, the two sources disagree by more than 50 metres although Census sits on the junction. 40 such junctions are on a named list, each with its Census point within 50 metres of where OpenStreetMap puts the junction (or, for the one with no OpenStreetMap node on both roads, within 50 metres of each road); 38 are added at the Census point, and 2 are held back as the same corner as a junction already in the table. No junction outside the city of Riverside is added this way. Every v2.7.0 value is unchanged; the under-10 file and the county table are byte-identical to v2.7.0. See [CHANGELOG.md](CHANGELOG.md) and [METHODOLOGY.md](METHODOLOGY.md).

**v2.7.0 adds Census commuting and household columns to the county table.** Sixteen columns, no row: `acs_workers_16_plus`, five `acs_commute_*` counts of workers by means of transportation to work, `acs_households` and `acs_households_no_vehicle`, each with its margin of error, from the American Community Survey 2020-2024 5-year estimates (tables B08301 and B08201), joined by county FIPS code. Each is one estimate for 2020-2024, the same on each year's row, not a count for that year. No rate, ratio or share is computed from them. Every v2.6.1 value is unchanged; both junction files are byte-identical to v2.6.1. See [CHANGELOG.md](CHANGELOG.md), [DATA-DICTIONARY.md](DATA-DICTIONARY.md) and [METHODOLOGY.md](METHODOLOGY.md).

**v2.6.1 deposits the under-10 file on Zenodo.** The v2.6.0 Zenodo record (10.5281/zenodo.25076894) was published without `data/california-junctions-under-10.csv` because of a fault in the release script. v2.6.1 adds it. No row of any file changed; the under-10 file's header names v2.6.1. See [CHANGELOG.md](CHANGELOG.md).

**v2.6.0 adds a third file, junctions with 1 to 9 reported crashes.** `data/california-junctions-under-10.csv` lists 44,034 junctions with 1 to 9 reported crashes in 2023-2025, each confirmed by the same check as a ranked junction (the Census echo names the city and both roads, and the crash reports' own coordinate is within 50 metres), with the same columns, including the v2.5.0 person-level counts. They are not ranked: rows are listed by county, city and road names. They come only from the 193 cities the dataset read before v2.3.0. No row of any v2.5.0 file changed; `california-junctions.csv` and the county table are byte-identical to v2.5.0. See [CHANGELOG.md](CHANGELOG.md) and [METHODOLOGY.md](METHODOLOGY.md).

**v2.5.0 adds two counts of people hurt in pedestrian and bicycle crashes.** Eight columns, no row: `killed_in_` and `injured_in_pedestrian_crashes` and `_bicycle_crashes` count everyone killed or injured in those crashes, not only pedestrians or cyclists; `pedestrians_killed`, `pedestrians_injured`, `cyclists_killed` and `cyclists_injured` count only the pedestrian or cyclist, as listed on the crash report, from the CCRS person-level records. Every crash was checked against the person file; deaths match in every crash. Every v2.4.0 value is unchanged. The county table is byte-identical to v2.4.0. See [CHANGELOG.md](CHANGELOG.md) and [METHODOLOGY.md](METHODOLOGY.md).

**v2.4.0 checks the near misses again.** Of the pairings with 10 or more crashes that v2.2.0 and v2.3.0 rejected, the 973 with a coordinate on the crash records that were rejected because Census found no location, or because the address it echoed did not match, were checked again under the same rule, with more written forms in the matching table. 131 passed and are added (7,547 rows). Seven more passed but are each the same corner as a junction already in the table under another name, so they are not listed twice: five are another spelling of a published junction, and two are corners where one road changes its name, so the crash reports name them two ways. No v2.3.0 row changed. The county table is byte-identical to v2.3.0. See [CHANGELOG.md](CHANGELOG.md).

**v2.3.0 covers every city and the unincorporated areas.** Up to v2.2.0, the junction table read only the 193 cities with at least ten junctions of ten or more crashes. v2.3.0 reads every other city and the unincorporated part of each county under the same floor, and adds the 1,611 that passed (1,369 outside any city, where `city` is `Unincorporated`). For an unincorporated junction the county check stands in for the city. No v2.2.0 row changed. The county table is byte-identical to v2.2.0. See [CHANGELOG.md](CHANGELOG.md).

**v2.2.0 removes the per-city cap.** From v2.0.0 to v2.1.1, only the 50 pairings with the most crashes in each city were checked. v2.2.0 checks the rest with 10 or more crashes under the same rule and adds the 1,388 that passed; 43 of them were published in v1.x and left in v2.0.0. No v2.1.1 row changed. The county table is byte-identical to v2.1.1. See [CHANGELOG.md](CHANGELOG.md).

**v2.1.1 is a wording-only correction.** No data changed. METHODOLOGY.md takes the website's corrected wording on SWITRS, on where the junction locations come from, and on count noise; the junction CSV header no longer says "complete years only" beside "The most recent year is provisional". The county table is unchanged since v2.0.0, and its header still says v2.0.0: each file names the version that last built it. See [CHANGELOG.md](CHANGELOG.md).

**v2.1.0 adds three columns to the junction table:** `pedestrian_crashes`, `bicycle_crashes` and `fatal_crashes`. They are computed from the same archived 2026-11-10 CCRS files as v2.0.0, and no v2.0.0 figure changed: every row, and every value in the eight existing columns, is identical. The county table is byte-identical to v2.0.0.

**v2.0.0 rebuilt the junction table.** It uses the corrected freeway rule and
the 2026-11-10 CCRS retrieval, and its new rows were confirmed under one rule
with no Google geocoding. Read [CHANGELOG.md](CHANGELOG.md) before citing it: it
gives the two caveats and every figure that moved. Both tables now come from the
same retrieval. The notes beside each CSV carry its own dates; trust those over
the version number.

Years covered: 2023, 2024 and 2025. The junction files also have each year from 2016 to 2022, as crashes only. Field-by-field definitions are in
[DATA-DICTIONARY.md](DATA-DICTIONARY.md). How the tables were built, and what
they do and do not support, is in [METHODOLOGY.md](METHODOLOGY.md).

## What is included and what is not

The junction table lists surface-street junctions with at least 10 reported crashes in 2023-2025, each at a location confirmed by two independent sources, except 38 in the city of Riverside published under a named exception (v2.8.0; see [METHODOLOGY.md](METHODOLOGY.md)). It leaves out freeways and ramps (by design), junctions with fewer than 10 crashes (too few to rank; see below for the separate file), and junctions whose location could not be confirmed. A crash is counted when its report names the corner's two streets. There is no limit on how far from the corner it happened. A report that gives a house or block number, or the wrong kind of street, counts only within 250 feet of the cross street and under the other limits in [METHODOLOGY.md](METHODOLOGY.md) ("v6.0.0").

The under-10 file (v2.6.0, extended in v2.9.0) lists junctions with 1 to 9 reported crashes, unranked, from the same places as the junction table: cities and unincorporated areas statewide. Counts this small are not ranked; read "How precise the counts are" in the website methodology before comparing two rows.

How each location was checked, and how many pairings were left out for each reason, is in [METHODOLOGY.md](METHODOLOGY.md).

How a person listed twice, or missing from the person file, is handled is there too.

## Nothing here is modelled

No figure is estimated, imputed or filled in. Every number is a count of rows or
a sum of a column in the CCRS files named in the methodology. You can download
those files yourself and get the same answer.

Freeway and ramp pairings are excluded from the junction table by design — it is
a surface-street dataset.

## How to cite

Cite the **concept DOI**. It always resolves to the newest version, which is
what a citation should point at unless you specifically need the version you
read.

> The Accident Line (2026). *California crash data: surface-street junctions and county totals, 2023-2025*. Zenodo. https://doi.org/10.5281/zenodo.22669152

To pin the exact version you used:

> The Accident Line (2026). *California crash data: surface-street junctions and county totals, 2023-2025*, v6.0.0. Zenodo. https://doi.org/10.5281/zenodo.25685318

| | DOI |
|---|---|
| Concept — all versions, always the newest | [10.5281/zenodo.22669152](https://doi.org/10.5281/zenodo.22669152) |
| v1.0.0 | [10.5281/zenodo.22669154](https://doi.org/10.5281/zenodo.22669154) |
| v1.1.0 | [10.5281/zenodo.24145891](https://doi.org/10.5281/zenodo.24145891) |
| v1.1.1 | [10.5281/zenodo.24797887](https://doi.org/10.5281/zenodo.24797887) |
| v2.0.0 | [10.5281/zenodo.24840669](https://doi.org/10.5281/zenodo.24840669) |
| v2.1.0 | [10.5281/zenodo.24852827](https://doi.org/10.5281/zenodo.24852827) |
| v2.1.1 | [10.5281/zenodo.24859159](https://doi.org/10.5281/zenodo.24859159) |
| v2.2.0 | [10.5281/zenodo.25029596](https://doi.org/10.5281/zenodo.25029596) |
| v2.3.0 | [10.5281/zenodo.25031380](https://doi.org/10.5281/zenodo.25031380) |
| v2.4.0 | [10.5281/zenodo.25066957](https://doi.org/10.5281/zenodo.25066957) |
| v2.5.0 | [10.5281/zenodo.25071840](https://doi.org/10.5281/zenodo.25071840) |
| v2.6.0 | [10.5281/zenodo.25076894](https://doi.org/10.5281/zenodo.25076894) — its Zenodo record lacks `california-junctions-under-10.csv`; use v2.6.1 |
| v2.6.1 | [10.5281/zenodo.25077577](https://doi.org/10.5281/zenodo.25077577) |
| v2.7.0 | [10.5281/zenodo.25167462](https://doi.org/10.5281/zenodo.25167462) |
| v2.8.0 | [10.5281/zenodo.25172850](https://doi.org/10.5281/zenodo.25172850) |
| v2.9.0 | [10.5281/zenodo.25224819](https://doi.org/10.5281/zenodo.25224819) |
| v3.0.0 | [10.5281/zenodo.25229413](https://doi.org/10.5281/zenodo.25229413) |
| v3.1.0 | [10.5281/zenodo.25248746](https://doi.org/10.5281/zenodo.25248746) |
| v3.2.0 | [10.5281/zenodo.25323386](https://doi.org/10.5281/zenodo.25323386) |
| v4.0.0 | [10.5281/zenodo.25399283](https://doi.org/10.5281/zenodo.25399283) |
| v4.1.0 | [10.5281/zenodo.25557560](https://doi.org/10.5281/zenodo.25557560) |
| v5.0.0 | [10.5281/zenodo.25608008](https://doi.org/10.5281/zenodo.25608008) |
| v6.0.0 | [10.5281/zenodo.25685318](https://doi.org/10.5281/zenodo.25685318) |

Machine-readable citation metadata is in [CITATION.cff](CITATION.cff).

## Licence

**CC BY 4.0** — [LICENSE](LICENSE), full legal code, retrieved from
creativecommons.org.

Attribution is required, and attribution is the point: this dataset exists to be
republished with a link back. Credit *The Accident Line* and link to this
repository or to the DOI once one exists.

The underlying CCRS source data is public domain as published by the State of
California. CC BY 4.0 applies to this compilation — the pairing logic, the
county-code mapping, the verification and the assembled tables — not to the
State's raw records.

**City of San Diego.** The rows whose `second_source` is `city` were chosen by checking
the Census point against the City of San Diego's street file (Streets Repair Line
Segments, https://data.sandiego.gov/datasets/gis-streets-repair-segs/, downloaded
2026-12-27; Open Data Commons Public Domain Dedication and License). No coordinate of
the City's is in these files.

**OpenStreetMap.** The rows whose `second_source` is `openstreetmap` were chosen
by checking the Census point against OpenStreetMap's street map. No
OpenStreetMap data is in these files. © OpenStreetMap contributors, Open Database License (ODbL) 1.0, https://www.openstreetmap.org/copyright.

**Earlier copies carry different terms, deliberately.** Versions of these CSVs
published on the firm's earlier website before v1.0.0 carry the header *"Public domain
source data. Citation requested, not required"*. CC BY 4.0 is granted **at
v1.0.0 as an initial grant**, not as a change of terms; anything published
before it stays under the terms it was published with. See
[CHANGELOG.md](CHANGELOG.md).

## Where this comes from, and what is canonical

The website repository holds the source and the generator. This repository is
the **canonical citable copy** — it is what a DOI resolves to, and what a
citation should point at. Publication runs one way: generated there, released
here. The site never reads from this repository.

The human-facing pages built from the same data are at
<https://theaccidentline.com/california-crash-data/>.

## Provenance of this copy

Both junction files were built again from their sources for v6.0.0, from the CCRS files
in SOURCE-MANIFEST.md: 2023 to 2026 as retrieved 2026-12-17, and 2016 to 2022 as
retrieved 2026-12-22. The steps, in order, are in PIPELINE.md; the scripts are in
`research/dataset-releases/v6.0.0/` in the website repository. With no change put in,
the same build gives back v5.0.0's two junction files byte for byte. It refuses if a
row that did not change would get another figure. The county table is v5.0.0's, byte for
byte. The `acs_*` columns of
`data/california-crash-data.csv` are carried unchanged from v2.7.0. Each file is the
same, byte for byte, as the copy the website serves when the version is published; the
notes beside the website's copy name the version DOI once it exists.

Each version since v2.0.0 is published through the Zenodo API as a new version of the
record before it, not from a GitHub release of this repository. A version is identified
by its release commit, not by a tag:

| Version | Release commit |
|---|---|
| v3.0.0 | e0faf6da68d27e11214287bfbff0ab6179e7be28 |
| v3.1.0 | 92fe8f64f4818d75b39512eea676d085150b8a7e |
| v3.2.0 | ce55492c4eaf3356e68979b41795f9006017b631 |
| v4.0.0 | df7023def6448bb4c8144047064a8d5ff5cf2e0c |
