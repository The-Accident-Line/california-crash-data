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
  SOURCE-MANIFEST.md, InjuredWitnessPassengers hashes under "v3.2.0", below).
  v5.0.0 and v6.0.0 read the same files, and for the junction files' columns for 2016 to 2022
  the State's files of those years, retrieved 2026-12-22 (hashes under "v5.0.0", below)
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
- **People killed** and **people injured** — sums of `NumberKilled` and
  `NumberInjured` over those records. From v5.0.0, where a record counts nobody
  killed or injured and the report lists a person with an injury, the people it
  lists are counted. A count below zero adds nobody.
- **Seriously injured** — people the report lists with `ExtentOfInjuryCode`
  `SuspectSerious` or `SevereInactive`.
- **Pedestrian-involved** — crashes where `MotorVehicleInvolvedWith` is
  `B - Pedestrian`, the crash-level field on the CHP report, or, from v5.0.0,
  whose report lists a pedestrian among the parties or the people injured.
- **Bicycle-involved** — crashes where `MotorVehicleInvolvedWith` is
  `G - Bicycle`, or, from v5.0.0, whose report lists a bicyclist, a bicycle or an
  electric bicycle among the parties or the people injured.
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
  and `NumberInjured`, as defined above, summed over the junction's pedestrian or
  bicycle crashes.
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
  the report's own count, not a tally of these codes. Where the two disagree the
  report's count stands, with one exception: a report that counts nobody killed or
  injured, and lists a person with an injury, takes the people it lists.

The two can differ: a death in a pedestrian crash can be a driver's. Both are
counts of what the reports record: not adjusted for traffic, not a danger
ranking, and not FARS counts.

**Every crash was checked.** All 487,582 crashes at a published junction were
read against the person file, one by one. The build stops unless every junction
reproduces its published figures.

**A person listed twice.** The person file sometimes lists the same person more
than once. Where a report lists more people hurt than it counts, a repeated row is
counted once. The pedestrians and cyclists counted in a crash are never more than
the people killed or injured in it.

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
names both roads, and it names the city or, where the reports give no coordinate,
its point is inside the city's boundary. The crash reports' own coordinate is
within 50 metres or, where they give none, OpenStreetMap shows the two streets
meeting at one place in the city, within 50 metres of the Census point (from
v5.0.0). A junction outside any city passed the county check instead: the
Census match names both roads, falls in the same county as the crash reports,
and sits within 50 metres of their location.

Since v2.9.0 they come from the same places as the ranked table, cities and
unincorporated areas alike; v2.6.0 to v2.8.0 held only the 193 cities the
dataset read before v2.3.0. Through v4.1.0, pairings whose crash reports carried
no map coordinate were not checked, so they were not included.

In v5.0.0 the two sources agreed to within 12 metres at the median junction, and
37 metres at nine in ten. The file carries the same columns as the ranked table,
including the v2.5.0 pedestrian and cyclist counts, each reproduced from the
State's files before it was written.

A count this small is too noisy to rank: read the next section and the website
methodology's "How precise the counts are" before comparing two rows. From
v4.0.0, rows in one city at the same published point whose road names differ
only by a leading compass direction are one row, in either junction file
("Rows that name one corner", below), and from v5.0.0 more ways of writing one
corner are ("v5.0.0", below).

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
Most locations come from the US Census Bureau's address service, its geocoder. Each
of those is published only if the address Census echoes back names the same city and
both roads, and a second, independent source agrees within 50 metres. In v5.0.0,
1,946 pairings were placed on the Census Bureau's street map instead, under a
second rule ("v5.0.0", below). A location no second source confirms is dropped, never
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

With the exception, the junction table's 12,803 checked pairings break down as
7,831 confirmed; 2,416 confirmed against OpenStreetMap; 1,029 rejected, no location found at all; 507 rejected, the returned address did not match; 561 rejected, the two sources disagreed; 134 rejected, no second source available; 34 rejected, outside any city, the match was in another county; 291 rejected, the Census street map did not confirm one corner.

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
misspellings read one by one), and where Census had found no location it was
asked once more, its first answer counting. 131 were published. Seven more
passed but are the same corner as a junction already in the table under another
name, so they are not listed twice.

Where the crash reports name one corner two ways, by a second spelling or
because a road changes its name there, versions up to v3.2.0 counted the corner under
one pairing only. v4.0.0 merged one such case, a leading compass direction ("Rows that
name one corner", below). v5.0.0 counts a corner under every name its reports give it
("v5.0.0", below), and v6.0.0 counts more reports ("v6.0.0", below).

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
point alone. Five samples of the merged groups were read against the raw CCRS
records, and none was a wrong merge.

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

Nine pairings that passed named a corner the files already listed under another
name. v4.1.0 did not add their crashes to that row; v5.0.0 does. CHANGELOG.md lists
each.

Every published junction has at least 10 crashes over 2023-2025.

Freeway and ramp pairings are excluded. A road name counts as a freeway only with
a route designator and a number, or an explicit freeway word such as ramp or
connector. A road named Highway with no number is a surface street.

## How to read a ranking

Read it as a ranking by the number of crash reports. It does not rank danger, and it
does not measure traffic. Exposure is not in this data: there is no traffic volume, no pedestrian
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

## v6.0.0: corners added, and reports that give a number or the wrong kind of street

**Reports with a house or block number.** Some reports write a street with a number, such
as "3700 Camino del Rio West". Such a report counts at the corner its two streets name if
it puts the crash 250 feet or less from the cross street, or gives no distance. Its own map
location, if it has one, must be within 150 metres of the corner. If it has none, the
number must fit the block at the corner or the next one on the Census Bureau's street map
(TIGER/Line 2024 address ranges). Where that map gives no numbers, the report must state a
distance. Other reports with a number are not counted at a corner.

**Reports with the wrong kind of street**, such as Avenue for Boulevard, count under the
same distance and location limits, only where the Census Bureau's map has no street of the
written kind in the county and one kind of that name, and only where one of the two streets
is written that way. Where three or more such reports at a corner give a location, at least
half of them, and their middle point, must be within 150 metres of it, or none count.

A report counted in one of these two ways does not make a corner, move one or give it a
name. A report with the same department, number, date and time as another at the corner
counts once. The rules cover every year from 2016.

**Corners added.** 3,551 corners are new. For 3,150 of them the Census Bureau's
2024 street map gives the point, and OpenStreetMap puts the same two streets' meeting point
within 50 metres. For 392, in San Diego, the second map is the City of San Diego's
street file. That file and the Census Bureau's often agree to the metre in San Diego, and
the Census Bureau's lines there may come from the City's, so the two are not fully separate
sources. In every case the two streets meet at one place in the city on both maps. The
other 9 are corners whose two streets meet at two places, where the reports'
own locations show which one is meant. A corner was left out where three or more reports
gave a location and their middle point was elsewhere.

**Corners that reach ten.** A corner of the under-10 file that has ten crashes for the first
time in this version is ranked when the reports' middle location is within 50 metres of
its point, or when OpenStreetMap puts the corner there.

**Rows joined.** 680 rows were a second name for a corner with a row of its own, and
are part of it now. For 583 of them, both rows were at one point and one street was the
same. The other street differed only in its type, its direction, a letter or two, or a
highway's number in place of its name. Those are joined only where the Census Bureau's street
map shows one such corner and OpenStreetMap shows no other.
4,206 more names in the reports count at the corner they name, most of them one letter
wrong or a short form. Each was accepted by two programs written apart, or read one by one.

## v5.0.0: one row for one corner, every year from 2016, and people counted from the report's own list

**One corner, one row.** Police reports write one corner many ways. v5.0.0 counts
each corner once, under every name its reports give it: 6,331 rows are each made
from two or more, and 140,064 more reports of 2023 to 2025 are counted at the corner
they name. `data/california-junctions-older-names.csv` lists each v4.1.0 row that
changed, the row it is in now, and every other name counted at a corner.

- Two names are one corner when their two streets are alike once a street type or a
  direction that one of them leaves out is set aside, and they are at one published
  point, or up to 50 metres apart where the reports' own coordinates put both at one
  place. They are not joined where those coordinates are more than 150 metres apart, or
  where the reports point to a second corner with the same names.
- Two different street types are two streets when the place has both, such as 1st St
  and 1st Pl. When the Census Bureau's 2024 street file has only one of the two there,
  rows at one point are joined.
- Where a street changes its name at a corner, both names had to meet there in that
  street file.
- A side of the road, a block or a route number written beside a street's name is not
  part of the name. A report that gives a street address in place of a street was
  counted at no corner; v6.0.0 counts some of them ("v6.0.0", above).
- One list of spellings covers every year from 2016.

**Corners with ten or more reports, checked a second way.** Earlier versions left out
many pairings with ten or more crash reports. Often the Census Bureau's address service
had found nothing, given another place, or named another city, such as the one used for
mail. Some pairings had not been checked. v5.0.0 checked them against the Census
Bureau's street map, and 1,946 pairings passed. The rest are still left out.
To pass, two independent sources must put the corner within 50 metres of the same spot:

- The Census Bureau. Its street map shows the two streets meeting. For
  760 pairings its address service also gives that corner. For the
  other 1,186, the service found nothing, gave another place, or wrote a
  street another way.
- A second source. For 1,882 pairings it is OpenStreetMap. A point last
  edited in 2011 or earlier does not count, because it may be a copy of the Census map.
  For 64 it is the locations on the crash reports, which are the same
  reports the table counts. At least three reports, from three different days, must be
  within 50 metres of the corner, and at least two thirds of the reports that give a
  location within 150 metres.

The pairing must also pass these tests:

- The corner is in the city the reports name, or within 50 metres of its boundary. For a
  corner outside the cities, the same goes for the county's unincorporated area.
- The two streets meet at only one place there. Meeting points up to 150 metres apart
  count as one place, as on a divided road. Where nearly all the reports give one street
  type, only streets of that type count.
- Where three or more reports give a location, at least half of them, and their middle
  point, are within 150 metres of the corner. With fewer, this test cannot be made.

The published point comes from the Census Bureau's street map. In v5.0.0, junctions with
1 to 9 crashes were not checked this way.

**Rows taken out.** 541 rows of v4.1.0 are gone: rows named with a street address,
rows where half or more of the reports give names that did not pass the checks, and rows
whose two streets meet at two places, where the reports do not say which. The older
names file gives the reason for each row.

**Every year from 2016.** `crashes_2016` to `crashes_2022` count the reports of those
years by the same names. No other column includes them. A blank is not a zero: the
State's files have almost no local police reports for the place that year, or some of
that year's reports may name the streets in a way the count could not place.

The files read for those years, as downloaded on 2026-12-22:

| File | Bytes | SHA-256 |
|---|---|---|
| `crashes_2016.csv` | 209,047,747 | `dedbdadb004265b345b9b3a8f9e2adf9ca4ec47d4821d1ff99e1d6677fbec583` |
| `parties_2016.csv` | 246,075,779 | `a45d0cb1bf45af331c14427cdf9efdc4479eba49e016e8e3b18eb4261a21e7f4` |
| `injuredwitnesspassengers_2016.csv` | 79,763,681 | `d532f1d4213442a925262c628c3ee9fac551112678de7351424bbbb0c80f619d` |
| `crashes_2017.csv` | 208,248,064 | `009a9e86be7c5de8e233360052e8e3c22e7b3bcff636081a77fca60a588af61f` |
| `parties_2017.csv` | 245,475,712 | `b7738742139dd12e55ff40910ba614ba1c7608b33cefad1053346a53e2b39f50` |
| `injuredwitnesspassengers_2017.csv` | 78,202,881 | `722e6fa9a9ce33aa4137d78f7074e08f35a50ccbecd58f119b7d8a1d10f58bde` |
| `crashes_2018.csv` | 207,038,002 | `20776cdda11d487863a1529484ddb07fae2cb6d4187365674182c7ef4ba87140` |
| `parties_2018.csv` | 244,447,633 | `b648afd4c241361e4736c4c57e336c2ae4dcf4f6f57d3047188c11482ab11f86` |
| `injuredwitnesspassengers_2018.csv` | 75,964,088 | `6f6b503914c8e374592bb35b2225b9c258bae14bff5a435c221791ada2525902` |
| `crashes_2019.csv` | 203,104,338 | `434a130d3fe02ff774a5f76ee3c7f6cce1c9e1992523f39c77a828f48abfb57c` |
| `parties_2019.csv` | 238,413,363 | `974fa80eadec8aab72c53ae1ad9ed613c5b94bc242d5fc2d87dda478a104e7bc` |
| `injuredwitnesspassengers_2019.csv` | 74,673,331 | `76d6c7eaadec5084aa54a3fb75cb0fbecd8ee497b40ffc155c9de601f415af6d` |
| `crashes_2020.csv` | 159,649,554 | `8ae10ed3f81fb16b543767fa44f984fc25c162953f9c2e2383065a7ca425ef85` |
| `parties_2020.csv` | 180,343,669 | `fa6e293d7616d613f9101a2e345046f631bb73c5320915448dadb037571f949e` |
| `injuredwitnesspassengers_2020.csv` | 54,095,023 | `0347836bc5bfae5f765a3f767d3b5ab01ff4fd2c2b036bff5cf550eb99197000` |
| `crashes_2021.csv` | 188,458,116 | `32372259b26704cac6d8ae14df0b1d627f35065661a62e8ca7a96babd1196cec` |
| `parties_2021.csv` | 213,637,443 | `c88ecc679c10c9e0ae4b1a90d4b13c944df8f6687f34ce4f19b422e4d461135d` |
| `injuredwitnesspassengers_2021.csv` | 65,379,311 | `b6fb6f2a45c16f5f8e7890a42e9fb8ad599d497431c8ace88f9ce246a099b2d2` |
| `crashes_2022.csv` | 185,052,322 | `37f9b7dac5bf84b8846b2725b3aa6c19e378589fb273a4be21e92125265f69d3` |
| `parties_2022.csv` | 208,397,682 | `a5340c7d98b5d77d9efa22d5673e5af8dd6f69c17d00e1e89940ad6e3d956f77` |
| `injuredwitnesspassengers_2022.csv` | 64,875,068 | `737d285cda9597b6d000cb7ba9a0a0acd03d97ccf22638ab7c52ed61786c1550` |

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
