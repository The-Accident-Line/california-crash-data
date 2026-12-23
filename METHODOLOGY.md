# Methodology

The authoritative version of this document is published at
<https://theaccidentline.com/california-crash-data/methodology/>. This copy travels
with the data so the dataset is self-describing; where the two differ, the
published page is canonical.

## The source

The **California Crash Reporting System (CCRS)**, published by the California
Highway Patrol on the California Open Data Portal. It is public domain, and it
needs no account, no key and no form.

- Dataset: California Crash Reporting System (CCRS)
- Publisher: California Highway Patrol
- Licence: public domain, as published on data.ca.gov
- Field definitions: CCRS Raw Data Export Layout, 9/27/2024, California Highway
  Patrol Information Technology Section
- Retrieved: 2026-09-02 for v1.0.0; 2026-11-10 for the county table from v1.1.0
  and for both tables from v2.0.0, including the three columns v2.1.0 adds and
  the rows v2.2.0, v2.3.0 and v2.4.0 add (the November files and their hashes are in
  SOURCE-MANIFEST.md and SOURCE-MANIFEST-HISTORY.md); 2026-12-10 for the
  InjuredWitnessPassengers files behind v2.5.0's person-level columns (hashes
  under "Two counts of people hurt", below); **2026-12-15 for every table and
  column from v3.0.0** (the Crashes, Parties and InjuredWitnessPassengers files
  for 2023 to 2026, including the State's re-issued Parties_2025; Crashes and
  Parties hashes in SOURCE-MANIFEST.md, InjuredWitnessPassengers hashes under
  "v3.0.0", below); **2026-12-17 for every table and column from v3.2.0**
  (the State re-published all twelve files; Crashes and Parties hashes in
  SOURCE-MANIFEST.md, InjuredWitnessPassengers hashes under "v3.2.0", below)
- Portal: <https://data.ca.gov/dataset/ccrs>

The table below lists the 2026-09-02 files. Files used, as downloaded — byte counts, SHA-256 hashes and the portal
resource URLs for all six are in [SOURCE-MANIFEST-HISTORY.md](SOURCE-MANIFEST-HISTORY.md),
which also records the private R2 archive holding a copy of each:

| File | Bytes |
|---|---|
| `crashes_2023.csv` | 193,732,146 |
| `parties_2023.csv` | 211,652,130 |
| `crashes_2024.csv` | 197,631,820 |
| `parties_2024.csv` | 217,102,627 |
| `crashes_2025.csv` | 187,075,855 |
| `parties_2025.csv` | 210,730,895 |

## Nothing is modelled

If a number appears in these tables it is a count of rows or a sum of a column
in the files above. No figure is estimated, imputed or interpolated.

## What each figure means

- **A crash** — one record in the CCRS Crashes file. Rows flagged `IsDeleted`
  are excluded.
- **People killed** — sum of `NumberKilled` over those records.
- **People injured** — sum of `NumberInjured` over those records.
- **Pedestrian-involved** — crashes where `MotorVehicleInvolvedWith` is
  `B - Pedestrian`, the crash-level field on the CHP report.
- **Bicycle-involved** — crashes where `MotorVehicleInvolvedWith` is
  `G - Bicycle`.
- **Motorcycle-involved** — crashes with at least one party in the CCRS Parties
  file whose `Vehicle1TypeDesc` is exactly "Motorcycle". Motor-driven cycles
  and scooters of 15hp or less are a separate CCRS category and are not
  included.

## County codes

CCRS records a county as a number. The export layout defines the field as "the
unique code of the county in which the crash occurred" but does not publish the
list, so the mapping used here is the State's own published list of California
county codes from the Secretary of State. It was checked against the data before
use: records coded 19 carry Los Angeles County city names, and records coded 37
carry San Diego County city names.

Records whose county code falls outside 1-58 are left out of the county tables
and counted separately rather than being assigned to a county — 2 records in
2023, 18 in 2024 and 39 in 2025. They remain in the statewide totals.

## Two counts of people hurt in pedestrian and bicycle crashes (v2.5.0)

v2.5.0 adds two measures to every junction row, each for pedestrians and for
cyclists, 2023-2025:

- **Deaths and injuries in pedestrian or bicycle crashes**
  (`killed_in_pedestrian_crashes`, `injured_in_pedestrian_crashes`,
  `killed_in_bicycle_crashes`, `injured_in_bicycle_crashes`): `NumberKilled`
  and `NumberInjured` summed over the pairing's crashes flagged `B` or `G`.
  This counts everyone killed or injured in those crashes, not only
  pedestrians or cyclists. It is not the number of pedestrians or cyclists
  killed or injured.
- **The pedestrian or cyclist themselves killed or injured**
  (`pedestrians_killed`, `pedestrians_injured`, `cyclists_killed`,
  `cyclists_injured`): this counts only the pedestrian or cyclist, as listed on
  the crash report, from the CCRS person-level records
  (`InjuredWitnessPassengers`, joined on `CollisionId`), in any crash at the
  pairing. Killed is `ExtentOfInjuryCode` `Fatal`; injured is any other
  non-blank code. The CCRS layout lists four values; the files also carry
  three it does not list (`ComplaintOfPainInactive`, `OtherVisibleInactive`,
  `SevereInactive`), counted as injured. The crash file's `NumberInjured` is
  the report's own count, not a tally of these codes; where the two disagree
  the crash is listed, not adjusted.

The two can differ: a death in a pedestrian crash can be a driver's, and a
pedestrian can be hurt in a crash not flagged as a pedestrian crash. Both are
counts of what the reports record: not adjusted for traffic, not a danger
ranking, and not FARS counts.

**Every crash was checked.** The build stops unless every junction reproduces
its published `crashes`, `killed`, `injured`, `pedestrian_crashes` and
`bicycle_crashes`, and unless, in every one of the 146,595 crashes at the 7,863
junctions, the person file's deaths equal the crash file's `NumberKilled`. They
are equal in every crash.

**What is left out of the person-level counts, with the reason:**

- 331 repeated person rows in 77 crashes, removed because the crash file shows
  they are extra (a row is removed only then; two real passengers can share
  every attribute).
- 16 crashes whose person rows do not match the crash file. Their person
  record cannot be read, so they add nothing to the person-level counts, and
  those counts at their junctions may be too low until the State files the
  missing person rows.
- 2 crashes record an injury and have no person rows.

Injuries differ between the two files in 74 crashes; they are listed in the
build record, not adjusted.

From v3.2.0 the person files are those retrieved on 2026-12-17 with the
Crashes files (hashes under "v3.2.0", below); for v3.0.0 and v3.1.0, those
retrieved on 2026-12-15 (hashes under "v3.0.0"). Before v3.0.0: the person files were
retrieved on 2026-12-10, a month after the Crashes files;
the portal had replaced every InjuredWitnessPassengers resource that day. SHA-256
of each file as downloaded:

| File | Bytes | SHA-256 |
|---|---|---|
| `injuredwitnesspassengers_2023.csv` | 65,326,962 | `cffafed68a30305bebc3bb9cb64fb28cf374484add454b7b45ea2079e1d7857c` |
| `injuredwitnesspassengers_2024.csv` | 64,057,761 | `5c5df3b202814cd2a5501edb58dfb5a23b090e6b5585b111c3f7b75a8e2d89e5` |
| `injuredwitnesspassengers_2025.csv` | 62,052,017 | `1a1725dd3663a9e6116b5764734be21da1348aab837aa4c730c2f1da4924c890` |

## Junctions with 1 to 9 reported crashes (v2.6.0; extended in v2.9.0)

`data/california-junctions-under-10.csv` lists junctions with 1 to 9 reported
crashes in 2023-2025. They are not ranked, and they are not in any ranked
table.

A junction in a city passed the same check as a ranked one: the Census echo
names the city and both roads, and the crash reports' own coordinate is within
50 metres. A junction outside any city passed the county check instead: the
Census match names both roads, falls in the same county as the crash reports,
and sits within 50 metres of their location.

Since v2.9.0 they come from the same places as the ranked table, cities and
unincorporated areas alike; v2.6.0 to v2.8.0 held only the 193 cities the
dataset read before v2.3.0. Pairings whose crash reports carried no map
coordinate were not checked, so they are not included. The counts of pairings
left out, by reason, are in the README; no total and no share is given.

The two sources agreed to within 12 metres at the median junction, and 38
metres at nine in ten. The file carries the same columns as the ranked table,
including the v2.5.0 pedestrian and cyclist counts, each reproduced from the
State's files before it was written.

A count this small is too noisy to rank: read the next section and the website
methodology's "How precise the counts are" before comparing two rows. From
v4.0.0, rows in one city at the same published point whose road names differ
only by a leading compass direction are one row, in either junction file
("Rows that name one corner", below).

## Census commuting and household columns (v2.7.0)

The county CSV and every city's file under `/data/cities/` end with sixteen
`acs_*` columns. They come from the U.S. Census Bureau's American Community
Survey 5-year estimates for 2020-2024, tables B08301 (means of transportation
to work) and B08201 (household size by vehicles available), retrieved from the
Census Summary File on December 13, 2026. A county joins by its county FIPS
code; a city joins by its Census place FIPS code. Each value is one estimate
for 2020-2024 as a whole, the same on every row of the county or city: it is
not a count for a year or for a junction. Each column has a `_moe` twin, the
margin of error the Census Bureau publishes. A blank cell means no published
value, never zero. These are commuting and household counts, not crash counts.
They are there so you can choose a denominator. The files compute no rate from
them, and no page shows them.

- `acs_workers_16_plus`: Workers 16 years and over.
- `acs_commute_car_truck_van`, `acs_commute_public_transit`,
  `acs_commute_motorcycle`, `acs_commute_bicycle`, `acs_commute_walked`: Of
  those workers, the ones who got to work by car, truck or van; by public
  transportation, not counting taxis; by motorcycle; by bicycle; or on foot. A
  trip that is not the trip to work is not counted.
- `acs_households`, `acs_households_no_vehicle`: Households, and households
  with no vehicle. These count households, not vehicles.
- Each `_moe` column: The margin of error of the column before it, at the
  Census Bureau's 90 percent level.

Each city's own file under `/data/cities/` holds that city's rows of the
junction table, with the city's Census commuting and household columns added
to the end of each row. The city files are on the website
(https://theaccidentline.com/california-crash-data/), not in this deposit.

## SWITRS, SafeTREC and TIMS

Three names come up constantly in California crash data and they are not
interchangeable.

- **SWITRS** — the Statewide Integrated Traffic Records System, the long-running
  CHP collision database. Since 2015 the CHP has submitted crashes
  electronically through CCRS.
- **SafeTREC** — the Safe Transportation Research and Education Center at
  UC Berkeley.
- **TIMS** — the Transportation Injury Mapping System, built by SafeTREC on
  SWITRS records. It geocodes collisions and offers free query and mapping
  tools, and it is a good tool if you want to *map* crashes rather than *count*
  them.

This dataset cites them as lineage and as a better tool for a different job. It
does not draw its numbers from them. Every figure here comes from the currently
published CCRS files, so that anything in these tables can be reproduced from a
download anyone can make without an account.

## How the junction locations were confirmed (v2.0.0)

The crash records carry the officer's coordinates, but those can be wrong.
Each junction's location comes from the US Census geocoder and is published only if the address Census
echoes back names the same city and both roads, and a second, independent source
agrees within 50 metres. A location no second source confirms is dropped, never
averaged.

**There is one named exception, in the city of Riverside (v2.8.0).**
Riverside's crash reports place many junctions at one of two points. The
second is a copy of the first turned about 0.67 degrees, a median of
138 metres away. Where that second point carries the crash reports' location,
the two sources disagree by more than 50 metres even though Census sits on the
junction. Version 2.8.0 publishes 38 such Riverside junctions at the Census
point. Each is on a named list, and on each the Census point is within 50
metres of where OpenStreetMap's street map puts the junction (median 4 metres,
largest 30); the one listed junction with no OpenStreetMap node on both roads,
Indiana Ave & Mary St, has its Census point 0 and 7 metres from the two roads.
2 more on the list are the same corner as a junction already in the table
under another name, so they are not listed twice. No junction outside the city
of Riverside is published this way. The list, with the evidence for each
junction, is `research/riverside-exception/exception-list.json` in the website
repository.

With the exception, the junction table's 11,383 checked pairings break down
as 7,591 confirmed by the crash records or by Google's version 1 check;
796 confirmed by OpenStreetMap (v4.1.0, below); 1,436 with no location from
Census; 810 with an echoed address that did not match; 592 with two sources
more than 50 metres apart; 102 with no second source; 36 matched in another
county; 18 the same corner as a junction already in the table; and 2 held back
in v3.0.0 where the State spells one road two ways (Corona, "Py" and "Pkwy").

In v2.0.0, every pairing not already published in v1 was checked under one rule:
the second source is the coordinate on the crash records themselves, and Google's
geocoder was not called. Junctions carried over from v1 keep v1's confirmation,
which used Google's geocoder where the crash records had no coordinate and as a
tie-breaker. CHANGELOG.md has the counts. From v4.1.0 a pairing with no
coordinate on the crash records can be confirmed by OpenStreetMap (below).

From v2.0.0 to v2.1.1, only the 50 pairings with the most crashes in each city
were checked. v2.2.0 removed that cap. The pairings it had kept out were checked
under the same v2.0.0 rule, with no Google call, and 1,388 were published.

Up to v2.2.0, only the 193 cities with at least ten junctions of ten or more
crashes were read. v2.3.0 also reads every other city and the unincorporated
part of each county, under the same floor, with no Google call, and
1,611 were published. A junction outside any city has no city to check
against: for it, the Census match had to name both roads and fall in the same
county as the crash records, and still had to sit within 50 metres of the
crash records' coordinate. CCRS gives such a crash the City Name
"Unincorporated" and a County Code, so the row says `Unincorporated` with its
county, and reproduces by those two fields.

v2.4.0 checked again, under the same rule, the pairings with 10 or more
crashes that v2.2.0 and v2.3.0 rejected because Census found no location or
because the address it echoed did not match, where the crash records carry a
coordinate. The rule did not change; the table of written forms the echoed
address is matched with gained more forms of the same kind (written-out
ordinals, route and county-road numbers, names written joined or split, and six
misspellings checked by hand), and where Census had found no location it was
asked once more, its first answer counting. 131 were published. Seven more
passed but are the same corner as a junction already in the table under another
name, so they are not listed twice.

Where the crash reports name one corner two ways, by a second spelling or
because a road changes its name there, the table counts the corner under one
pairing only, and the crashes filed under the other name are not in that row.
v4.0.0 merges one such case, a leading compass direction ("Rows that name one
corner", below); other differences still split a corner.

### Rows that name one corner (v4.0.0)

Two rows of either junction file are one corner when they are in the same city
and county, at the same published point, and name the same two roads once one
leading N, S, E or W is set aside. A road whose name is a letter (`E St`) keeps
its letter. Rows whose directions differ (`W` and `E`) are merged too, because
the point is the same. Rows in two cities are not merged, even at one point:
a city line can run through a corner, and the city column is the report's.

A merged row keeps the name, city, point, `agreementM` and second source of its
row with the most crashes (ties: most killed, then most injured), and every
count column is summed. A CCRS crash carries one road pair, so no crash is in
two rows. The derived columns (modes, people, injury-or-fatal, the year
columns) were recomputed from the raw CCRS files for each merged row and equal
the sums; deaths reconcile crash by crash.

Before merging, each group was checked against the CCRS reports' own
coordinates. A group is not merged when two of its rows each carry 3 or more
report coordinates and their medians are more than 150 metres apart; a row with
no coordinate never blocks a merge. The check blocked 0 of 2,789 groups. 5
groups were merged with a row that has no report coordinate, on the published
point alone. A hand check of five samples of the merged groups against the raw
CCRS records found no wrong merge.

3,172 rows are merged into 2,789. The junction table grows from 7,589 to 7,863
rows: 338 corners reach 10 crashes once their rows are merged, and 64 ranked
rows are merged into another ranked row. The under-10 file goes from 83,859 to
80,413 rows. `data/california-junctions-v3-to-v4.csv` lists every v3.2.0 row of
both files, the v4.0.0 row it became, and both ranks.

Some crash records carry mistyped coordinates, such as a point moved by exactly
a tenth of a degree, so a junction's count follows the road names on the
reports, not where each record's coordinates fall.

### Two more ways to confirm a junction (v4.1.0)

**San Jose police coordinates.** Most San Jose police reports write degrees,
minutes and seconds into a field the rest of CCRS fills with decimal degrees.
Up to v4.0.0 they were read as decimals and landed about 33 km away, so most
San Jose pairings failed the 50 metre rule. v4.1.0 reads them in the format
they were written in. The digits of some reports can be read two ways. Only a
report whose digits give one place inside the rectangle bounding San Jose lends
its coordinate; the others lend none, because a reading chosen by a corner
cannot then confirm that corner. Junctions in the parts of the city where the
digits read two ways are confirmed less often. 483 more pairings pass: 3 new
rows in the junction table, 464 in the under-10 file, and the rest spellings of
a corner merged by the v4.0.0 rule.

**Pairings with no coordinate in the State's files.** A pairing with 10 or more
crashes and no coordinate on any crash report had nothing to confirm its Census
point, and up to v4.0.0 it was not published. v4.1.0 checks it against
OpenStreetMap. The Census match must name the city and both roads, as for any
other junction. On OpenStreetMap the two roads must meet at one place inside
the city's boundary, within 50 metres of the Census point. Many of
OpenStreetMap's California streets were first copied from the Census Bureau's
TIGER street files, the source the Census geocoder also reads, so a junction
whose point no one has edited since that import is not independent and fails.
805 pairings passed and 795 rows were added.

The published point is the Census point. No OpenStreetMap coordinate, and no
other OpenStreetMap value, is in any file; `second_source` is `openstreetmap`
on the rows that rest on this check. Street map used:
© OpenStreetMap contributors, Open Database License (ODbL) 1.0, https://www.openstreetmap.org/copyright.

Nine pairings that passed name a corner the files already list under another
name. Their crashes are not added to that row. CHANGELOG.md lists each.

The under-10 file is still confirmed by the crash records' own coordinates
alone.

Every published junction has at least 10 crashes over 2023-2025.

Freeway and ramp pairings are excluded. A road name counts as a freeway only with
a route designator and a number, or an explicit freeway word such as ramp or
connector. A road named Highway with no number is a surface street.

## How to read a ranking

Read it as a ranking of busy places before you read it as a ranking of dangerous
ones. Exposure is not in this data: there is no traffic volume, no pedestrian
count, no signal inventory. A junction that carries more people will tend to
record more crashes.

Counts of this size are also noisier than they look. A crash count at one
junction is a count of rare events, and such counts vary from one period to the
next without anything changing on the ground: a junction that records ten
crashes could as easily have recorded anywhere from roughly four to sixteen. A
difference of two or three crashes between neighbouring rows is not a
difference.

## Sources

- California Crash Reporting System, California Open Data Portal
- Safe Transportation Research and Education Center (SafeTREC), UC Berkeley
- Transportation Injury Mapping System (TIMS)
- California Secretary of State, California County Codes
- U.S. Census Bureau, American Community Survey 2020-2024 5-year estimates, tables B08301 and B08201 (table-based Summary File)

## v3.2.0: the refresh on the 2026-12-17 files

The State re-published every 2023 to 2026 Crashes, Parties and
InjuredWitnessPassengers file after the 2026-12-15 capture; each file's size
and SHA-256 changed. v3.2.0 rebuilds every table on the files retrieved
2026-12-17 with the v3.0.0 pipeline, unchanged: each junction published in
v2.9.0 keeps its coordinate and confirmation, and pairings not published were
judged again from the Census answers on file (one pairing new to them took one
Census call and was rejected). Deaths reconcile crash by crash at every
junction, as in v3.0.0. CHANGELOG.md lists every value that moved.

The InjuredWitnessPassengers files read for v3.2.0, as downloaded on
2026-12-17:

| File | Bytes | SHA-256 |
|---|---|---|
| `injuredwitnesspassengers_2023.csv` | 65,327,180 | `39950a4f779f9fb138acc480ce0c5e39a47ff516ee889d0dbd67d74b287eaaa0` |
| `injuredwitnesspassengers_2024.csv` | 64,057,819 | `f8c210aecd4a1ab58b03fc6a2f8c255c3264865caa954896438386be4ed263ba` |
| `injuredwitnesspassengers_2025.csv` | 62,059,963 | `f3adfc5f586ad6066ffea70ecaf4fab95028a12d05872edc44eb8a2c3f0fce0f` |
| `injuredwitnesspassengers_2026.csv` | 54,756,065 | `9c29e002210a6b3f9bd2ab90bbbd625bc07335a1b19d7d4da9e825572ce5c784` |

## v3.0.0: the refresh on the 2026-12-15 files

Every table is rebuilt on the CCRS files retrieved 2026-12-15. Each junction
published in v2.9.0 keeps its published coordinate and its confirmation; its
counts come from the new files. Pairings not published before were judged
again under the same location check, from the Census answers already on file;
no Census call was needed for a pairing with 10 or more crashes. The State's
sums are kept as published, including the few rows with a number killed or
injured below zero (CHANGELOG.md gives them by year and column). The State's
files can hold more than one record for what looks like one crash; this
version counts every record and merges none, and gives no count of such pairs
until the rule for spotting one is written out in full. The partial year, 2026,
runs through November.

The InjuredWitnessPassengers files read for v3.0.0, as downloaded on
2026-12-15:

| File | Bytes | SHA-256 |
|---|---|---|
| `injuredwitnesspassengers_2023.csv` | 65,326,962 | `cffafed68a30305bebc3bb9cb64fb28cf374484add454b7b45ea2079e1d7857c` |
| `injuredwitnesspassengers_2024.csv` | 64,057,761 | `5c5df3b202814cd2a5501edb58dfb5a23b090e6b5585b111c3f7b75a8e2d89e5` |
| `injuredwitnesspassengers_2025.csv` | 62,057,449 | `37c7bb7627ae020cb79b7d18d40923781976ec73b407da6f92b21cbf9fd1fb79` |
| `injuredwitnesspassengers_2026.csv` | 54,282,547 | `07b7f5d68f2c3868e116c543be3c73a6d753f91a97d7d797df66c5df282007b2` |
