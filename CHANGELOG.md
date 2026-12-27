# Changelog

Versions follow the scheme recorded in the project's retrieval strategy.
v6.0.0 is current. It is v5.0.0 on the same files from the State, with corners
added, rows joined, and reports counted that give a house number or the wrong
kind of street. A version may rebuild one table and not the other: check the
notes beside each file.

## 6.0.0 — 2026-12-27: corrected totals, first in San Diego

A check of San Diego found corners that were missing or short of reports. The
causes were not only in San Diego, so every corner in the State was counted
again. Published totals change and 680 rows are joined with another, so this is a
major version. The State's files are the ones v5.0.0 used: 2023 to 2025
downloaded December 17, 2026, and 2016 to 2022 downloaded December 22, 2026.

| | v5.0.0 | v6.0.0 |
|---|---|---|
| `california-junctions.csv`, rows | 11,693 | 11,966 |
| `california-junctions-under-10.csv`, rows | 110,893 | 113,491 |
| Reported crashes in the two files, 2023 to 2025 | 473,601 | 487,582 |
| Fatal crashes in the two files, 2023 to 2025 | 3,737 | 3,863 |
| San Diego, rows in the two files | 2,320 | 2,897 |
| San Diego, reported crashes, 2023 to 2025 | 6,123 | 7,418 |
| San Diego, fatal crashes, 2023 to 2025 | 53 | 88 |

The totals of all reported crashes in a city, in a county and in the State do not
move.

**1. Reports that give a house or block number.** Some reports write a street with a
number, such as "3700 Camino del Rio West". Earlier versions counted them at no
corner. Such a report now counts at the corner its two streets name if it puts the
crash 250 feet or less from the cross street, or gives no distance. Its own map
location, if it has one, must be within 150 meters of the corner. If it has none,
the number must fit the block at the corner or the next one on the Census Bureau's
street map. Where that map gives no numbers, the report must state a distance. 3,950
reports of 2023 to 2025 are added this way, at 2,855 corners.

**2. Reports that give the wrong kind of street**, such as Avenue for Boulevard. They
count under the same distance and location limits, only where the Census Bureau's
map has no street of the written kind in the county and one kind of that name.
405 reports of 2023 to 2025 are added this way, at 349 corners.

For example, Camino Del Rio W & Kurtz St in San Diego goes from 3 reported crashes
and 0 people killed to 5 crashes and 1 person killed.

**3. Corners added.** 3,551 corners are new, 17 of them with 10 or more crashes.
Another 256 corners of the under-10 file reach 10 and are now ranked.

- 3,150 were placed on the Census Bureau's 2024 street map, and OpenStreetMap puts the
  same two streets' meeting point within 50 meters. An address service could not
  find them, and that kept them out before.
- 392 are in San Diego, where the second map is the City's own street file. The two
  maps often agree to the meter, and the Census Bureau's lines there may come from
  the City's. The City of San Diego publishes the file under the Open Data Commons
  Public Domain Dedication and License.
- 9 are corners whose two streets meet at two places, where the reports' own
  locations show which one is meant.

**4. Rows joined and names added.** 680 rows were a second name for a corner that has
its own row, and are now part of it. For 583 of them, both rows were at one point and
one street was the same. The other street differed only in its type, its direction, a
letter or two, or a highway's number in place of its name. Those are joined only where
the Census Bureau's street map shows one such corner and OpenStreetMap shows no other.
4,206 more names in the reports, most with one letter wrong or a short form, now
count at the corner they name: 3,191 reports of 2023 to 2025.

**5. The corner listed first.** In 18 cities, counties and unincorporated areas another corner
now has the most reported crashes for 2023 to 2025. In Moreno Valley, v5.0.0
had Alessandro Blvd & Perris Blvd (70) first, and this version has
Perris Blvd & Sunnymead Blvd (76).

**6. The files.** `second_source` has one new value, `city`: the City of San Diego's
street file (392 rows). `california-junctions-older-names.csv` follows the rows of
v4.1.0 and v5.0.0 to this version, and has one new column at the end,
`older_version`. No column moved. The same rules were run on every year from 2016,
so `crashes_2016` to `crashes_2022` change too. The county table does not change.

The build and its counts: `research/dataset-releases/v6.0.0/` in the website
repository.

## 5.0.0 — 2026-12-24: one row for one corner, every year from 2016, and people counted from the report's own list

Rows are joined, renamed, added and taken out, so this is a major version. The
2023 to 2025 figures come from the same State files as v4.1.0, downloaded
December 17, 2026. The 2016 to 2022 figures come from the files downloaded
December 22, 2026.

| | v4.1.0 | v5.0.0 |
|---|---|---|
| `california-junctions.csv`, rows | 8,661 | 11,693 |
| `california-junctions-under-10.csv`, rows | 80,877 | 110,893 |
| Reported crashes in the two files, 2023 to 2025 | 334,729 | 473,601 |

The two junction files together, and each city's and county's part of them, go
up by exactly the reports added below, less the ones on rows taken out: 140,064
added and 1,192 taken out. The totals of all reported crashes in a city, in a
county and in the State do not move at all.

**1. A corner is one row, under every name its reports give it.** Reports write
one corner many ways: with or without St or Ave, with or without North, with
the block, with a route number. Earlier versions counted some of those
spellings as corners of their own and left others out. 6,331 rows are now each
made from two or more, and 140,064 more reports are counted at the corner they
name. One list of spellings covers every year from 2016.

- Two names are joined at one point, or up to 50 meters apart when the reports'
  own coordinates put both at one place. They are not joined when those
  coordinates are more than 150 meters apart.
- Two different street types are two streets when the place has both, such as 1st St and
  1st Pl. When the Census Bureau's 2024 street file has only one of the two there, rows at
  one point are joined unless another check keeps them apart: Howe Ave & Hurley Ave is now
  counted at Howe Ave & Hurley Way.
  2,363 rows with 2,595 reports were joined that way.
- Where a street changes its name at a corner, both names had to meet there in a
  2024 street file of the Census Bureau. 82 corners were joined this way, and
  `other_street_names` gives the second name.
- A joined row usually keeps the name and the point of the row with the most crashes.
- `california-junctions-older-names.csv` is new. It gives every row of v4.1.0
  whose name or number of crashes changed, the row it is in now, and every other
  name counted at each corner.

**2. A correction: the side of the road, the block and the route number.** Three
things that officers write beside a street's name were misread in every version
from 1.0.0 to 4.1.0. The methodology page listed "roadway direction" among the
exclusions. For ordinary streets that was our mistake.

- The side of the road. "Watt Ave N/B", the northbound side of Watt Ave, was taken
  for a freeway and left out. "Watt Avenue Northbound" was counted, but as a
  separate corner.
- The State route number after the name. "Beach Boulevard (SR 39)" was left out.
- The block. "Whittier Blvd (4400 Block)" was counted, but as a separate corner.

All are now read as the street they name. The test also missed some freeways and
ramps, such as "U.S. 101 Southbound". Reports naming those are now left out.

| Reports of 2023 to 2025 | Reports |
|---|---|
| Left out before, a direction | 7,117 |
| Left out before, a route number after the name | 1,899 |
| Left out before, a street named after a freeway, such as Freeway Dr in Napa | 125 |
| Counted as a separate corner, the block | 12,934 |
| Counted as a separate corner, a direction or a route number | 2,673 |
| Counted before, now left out as naming a freeway or a ramp | 1,161 |

Of the 9,141 left out before, 3,096 are from unincorporated Sacramento County
and 1,298 from unincorporated Los Angeles County. Fair Oaks Blvd & Watt Ave in
Sacramento County was published at 65 crashes for 2023 to 2025 in version 4.1.0
and is 109 in this version. A freeway with a direction, such as "SR-99 N/B", is
still left out. In most cases a numbered state route is left out even where it is
a city street: El Camino Real is counted when the report gives that name, and not
when it says only "SR-82".

**3. The corner listed first was wrong in some places.** In 160 cities and counties
another corner has the most reported crashes for 2023 to 2025 once every name is
added up. Berkeley is one: v4.1.0 had
Ashby Av & College Av (13) first, and this version has
Frontage Rd & University Av (33). In 55 more, a tie for first is new or broken.

**4. Corners added.** 1,006 corners of the under-10 file have 10 or more crashes once
every name is counted, and are ranked. 2,126 ranked corners were in neither file:

- 1,623 were placed on the Census Bureau's street map, and OpenStreetMap or the crash records' own coordinates put them within 50 meters of the same point.
- 355 reach 10 crashes only when every name is counted.
- 82 had passed an earlier check and not been listed.
- 55 were found with the small corners, and have 10 or more once every name is counted.
- 11 had failed on distance alone, and pass with the reports that name the block, a side of the road or a route number.

39,718 smaller corners are new in the under-10 file.

Of these 2,126, 231 were checked against the crash records' own coordinates and
1,895 against OpenStreetMap. An OpenStreetMap point last edited in 2011 or earlier does
not count, because it may be a copy of the Census map. Corners that version 4.1.0
published stay if a person edited them in 2009 or 2010. The methodology page gives
the test for the corners placed on the street map:
https://theaccidentline.com/california-crash-data/methodology/#second-way

**5. Rows taken out.** 541 rows of v4.1.0, with 1,192 reports, are gone. 212 were
named with a street address, such as "1200 Main St". An address is a place along
a block, not a corner, and reports that give one are counted at no corner. At
others, half or more of the reports give names that did not pass the checks. At
the rest, the two streets meet at two places, and the reports do not say which.
The ranked corners among these:
Church St & Elm Ave in Rancho Cucamonga; Blacow Rd & Mowry Ave in Fremont; Howe
Ave & University Ave (n) in Sacramento; Callen St & Monte Vista Ave in
Vacaville; Monier Cir & Sunrise Blvd in Rancho Cordova; Orange Dr & Orange Tree
Cir in Vacaville; Buckingham Way & Winston Dr in San Francisco; Poway Rd & Sabre
Springs Pkwy in San Diego; Paseo Padre Pkwy & Thornton Ave in Fremont; Brea
Canyon Rd & Pathfinder Rd in Diamond Bar; Evora Rd & Willow Pass Rd in Contra
Costa County; E M St & S Mt Vernon Ave in Colton; Bradshaw Rd & Goethe Rd in
Sacramento County; City Center Dr & Foothill Blvd in Hayward; Henry Rd & Santa
Fe Rd in San Joaquin County; N Pennsylvania Ave & W Mill St in Colton; Olde
Highway 80 & Pecan Park Ln in San Diego County; Fulton Ave & Loma Vista Dr in
Sacramento County; Benita Dr & Coloma Rd in Rancho Cordova; Garfield Ave &
Verner Ave in Sacramento County; Folsom Blvd & Norcade Cir in Sacramento County;
Herndon Ave & Temperance Ave in Clovis; Park Plaza Dr & Towne Center Dr in
Cerritos; Barranca Ave & Garvey Ave N in West Covina.
The names file gives the reason for each row.

The map point of Park Ave & W 18th St in Costa Mesa moved: it was that
of a street with a like name. No count changed.

9 rows of v4.1.0 with few crashes moved by 5 to 119 meters, to the point
where two sources put their corner, and each is now part of that corner's row.

**6. Every year from 2016.** Seven columns, `crashes_2016` to `crashes_2022`, are new
in both junction files. No other column includes those years. A blank is not
known. The State's files have almost no local police reports for that year, or some
of that year's reports may name the streets in a way the count could not place. A
blank is not a zero.

**7. People are counted from the report's own list where its totals leave them
out.** A crash now counts as an injury or fatal crash when the report's own number
says so, or when the report lists a person with an injury. A crash now counts as
a bicycle or a pedestrian crash when its report lists a bicyclist, a bicycle, an
e-bike or a pedestrian, even where the crash code says something else or is
blank. The same reports, by the two rules, in the junction files:

| 2023 to 2025, the junctions of this version | v4.1.0's rule | v5.0.0's rule |
|---|---|---|
| People killed | 3,983 | 3,984 |
| People injured | 309,795 | 309,813 |
| Injury or fatal crashes | 223,123 | 223,135 |
| Pedestrian crashes | 24,440 | 25,709 |
| Bicycle crashes | 18,935 | 22,046 |
| Pedestrians injured | 23,128 | 23,171 |
| Cyclists injured | 18,793 | 18,820 |

The county table follows the same rule. Its counts of all crashes do not change.

| County table, 2023 to 2025 | v4.1.0 | v5.0.0 |
|---|---|---|
| Reported crashes | 1,229,689 | 1,229,689 |
| People killed | 11,823 | 11,826 |
| People injured | 699,945 | 700,058 |
| Injury or fatal crashes | 508,042 | 508,118 |
| Pedestrian crashes | 39,459 | 42,185 |
| Bicycle crashes | 29,032 | 34,823 |

Two columns are new in both junction files: `suspected_serious_injuries`, the
people a report lists with a serious injury, and `fatal_or_serious_injury_crashes`.

**8. The layout of the files changed.** The column names are now the first line of
every CSV. The notes that stood above them are in a text file beside it, named
`<the file's name>-readme.txt`. Code that skipped lines starting with `#` still
works. No column was moved, renamed or taken out, and the new ones are at the end.
`roads_standard` gives the two streets in one style of spelling. `roads` keeps the
spelling of the reports.

**9. On the website only: a blank box is no longer read as an answer.** Where an
officer left a coded box blank, the crash lists and the map had shown the first
answer on that box's list. 3,698 crashes of 2023 to 2025 with no collision type
were shown as head-on. They now say "Not stated". No figure in the deposited files
came from those boxes. Weather written as "unknown" is now read as not recorded
too, in 10 crashes.

The build and its counts: `research/dataset-releases/v5.0.0/` in the website
repository.

## 4.1.0 — 2026-12-23: more junctions confirmed, in San Jose and where the State gives no coordinate

No published junction moves, changes its name or leaves. Two changes are made
in this one version, and each is counted apart. The source files are v4.0.0's,
the CCRS capture of 2026-12-17. The county table does not change. The floor,
the Census check and the 50 m rule are as before, and Google was not asked.

| | v4.0.0 | Change 1, San Jose | Change 2, OpenStreetMap | v4.1.0 |
|---|---|---|---|---|
| `california-junctions.csv` | 7,863 | +3 | +795 | 8,661 |
| `california-junctions-under-10.csv` | 80,413 | +464 | 0 | 80,877 |

**Change 1. San Jose police coordinates are read in the format they were
written in.** Most San Jose police reports write degrees, minutes and seconds
into a field the rest of CCRS fills with decimal degrees. Read as decimals they
land about 33 km away, so most San Jose pairings failed the 50 m rule. The
digits of some reports can be read two ways. Only a report whose digits give
one place inside San Jose lends its coordinate, because a reading chosen by a
corner cannot then confirm that corner. Junctions in the parts of the city
where the digits read two ways are therefore confirmed less often. 483 more
pairings pass and none is lost. Six published San Jose junctions, all in the
under-10 file, gain the crashes of another spelling of the same corner, by
v4.0.0's merge rule:

| Junction | Crashes in v4.0.0 | In v4.1.0 | Spelling added (crashes) |
|---|---|---|---|
| E San Carlos St & S 3RD St | 5 | 7 | 3RD St & San Carlos St (2) |
| Coleman Av & Taylor St | 4 | 8 | Coleman Av & W Taylor St (4) |
| Forest Av & Monroe St | 3 | 6 | Forest Av & N Monroe St (3) |
| Hedding St & Monroe St | 1 | 2 | N Monroe St & W Hedding St (1) |
| 19TH St & Julian St | 1 | 3 | E Julian St & N 19TH St (2) |
| Floyd St & S Almaden Av | 1 | 5 | Almaden Av & Floyd St (4) |

**Change 2. Junctions the State's files give no coordinate for are checked
against OpenStreetMap.** Some pairings with 10 or more crashes have no
coordinate on any crash report, so nothing could confirm the Census point. They
are now checked against OpenStreetMap. The two roads must meet at one place on
that map, inside the city the reports name, within 50 m of the Census point.
Many of OpenStreetMap's California streets began as a copy of Census street
files, so a junction no one has edited since that copy fails: it is not a
second source. 805 pairings passed and 795 rows are added. Two of the pairings
name one corner and are one row (Oakland: Broadway & Grand Av (12) + Broadway & W Grand Av (12)).
**The latitude and longitude are the Census point. No OpenStreetMap coordinate
or other OpenStreetMap value is in any file.** Street map used for the check:
© OpenStreetMap contributors, Open Database License (ODbL) 1.0, https://www.openstreetmap.org/copyright.

**A new last column, `second_source`, in both junction files.** It says what
each location was checked against, so the rows of change 2 can be told apart:
`ccrs`, `google`, `openstreetmap` or `ccrs_riverside`. DATA-DICTIONARY.md
defines each.

**Passed and not listed.** Nine pairings that passed name a corner the
files already list under another name. Their crashes are not added to that row.
v4.0.0's merge rule covers two of them. Merging those would rename a published row
(Redding) or take one out of the under-10 file (Claremont), which is a major
version. The other seven are outside that rule: the roads differ by more than a
leading N, S, E or W. All nine are left for a major version to settle:

| Place | Pairing held | Crashes | The corner is listed as (crashes) |
|---|---|---|---|
| Sacramento | La Mancha Way & Mack Rd | 22 | Mack Rd & Valley Hi Dr (41) |
| Sacramento | Arden Way & Blumenfeld Dr | 15 | Arden Way & Harvard St (15), new in this version |
| Rancho Cucamonga | Archibald Av & Base Line Rd | 15 | Archibald Av & Baseline Rd (15) |
| Redding | E Cypress Avenue & Hilltop Drive | 14 | Cypress Ave & Hilltop Drive (10) |
| Sacramento | Franklin Blvd & Sutterville Rd | 12 | 12TH Ave & Franklin Blvd (12) |
| Madera | Tozer St & Yosemite Av | 11 | Tozer St & Yosemite Av E (16), new in this version |
| Claremont | Foothill Bl & Mountain Av | 10 | Foothill Bl & N Mountain Ave (1), in the under-10 file |
| Downey | Florence Av & Vultee Av | 10 | Arrington Av & Florence Av (10), new in this version |
| Rancho Cucamonga | Baseline Rd & Carnelian St | 10 | Base Line Rd & Carnelian St (13), new in this version |

The build, its counts and the list of what was left out:
`research/dataset-releases/v4.1.0/` and
`research/county-search/second-source-2026-12-23/` in the website repository.

## 4.0.0 — 2026-12-18

Rows that name one corner are merged, in both junction
tables. Two rows are one corner when they are in the same city and county, at
the same published point, and name the same two roads once one leading N, S, E
or W is set aside (`W Jackson St` and `Jackson St`); a road whose name is a
letter (`E St`) keeps its letter. Rows whose directions differ (`W` and `E`)
are merged too, because the point is the same. Rows in two different cities
are not merged, even at one point. A merged row keeps the name, city, point,
`agreementM` and second source of its row with the most crashes, and every
count column is summed: a CCRS crash carries one road pair, so no crash is in
two rows.

Before merging, each group was checked against the CCRS reports' own
coordinates: a group is not merged when two of its rows each carry 3 or more
report coordinates whose medians are more than 150 m apart. The check blocked
0 of 2,789 groups. 5 groups were merged with a row that has no report
coordinate, on the published point alone.

The result is **274 more ranked junctions**: california-junctions.csv goes from
7,589 to 7,863 rows. 338 corners reach 10 crashes once their rows are merged
and move up from the under-10 file, and 64 ranked rows are merged into another
ranked row. california-junctions-under-10.csv goes from 83,859 to 80,413 rows.
In all, 3,172 rows are merged into 2,789. No crash is added or removed: the
source files are v3.2.0's, the CCRS capture of 2026-12-17. The county table
does not change.

Ranks move, and rows leave both files, so this is a major version.
**california-junctions-v3-to-v4.csv** lists every v3.2.0 row of both files
with the v4.0.0 row it became, its crashes, and its rank and county rank in
each version. Every derived column (modes, people, injury-or-fatal, the three
year columns) was recomputed from the raw CCRS files for the merged rows and
reproduces the summed values exactly. The rule, the guard and the samples read:
`research/bl38-merge-proposal.md` §§ 7, 12 and 14; the build:
`research/dataset-releases/v4.0.0-pipeline.json`.

## 3.2.0 — 2026-12-17: each junction's crashes by year, on the 2026-12-17 files

**No row is added or removed, and no junction moves.** Every table is rebuilt
on the CCRS files retrieved from data.ca.gov on 2026-12-17: the State
re-published all twelve 2023 to 2026 Crashes, Parties and
InjuredWitnessPassengers files after the 2026-12-15 capture v3.0.0 and v3.1.0
were built from (each file's size and SHA-256 changed; Crashes and Parties
hashes in SOURCE-MANIFEST.md, the 2026-12-15 ones moved to
SOURCE-MANIFEST-HISTORY.md, InjuredWitnessPassengers hashes in METHODOLOGY.md
under "v3.2.0"). The v3.0.0 pipeline ran unchanged; the one pairing new to the
Census cache took one Census call and was rejected. What the new files move,
each by late reports:

- `data/california-junctions.csv`: two crash counts, Long Beach, Alamitos Av &
  Anaheim St, and Riverside, Magnolia Ave & Ramona Dr, 10 to 11 each (one 2025
  crash each). No other value changes; the rows below them shift down one
  place in the ranking.
- `data/california-junctions-under-10.csv`: one crash count, Long Beach, 4TH St
  & Atlantic Av, 5 to 6.
- `data/california-crash-data.csv`: 23 cells in 10 county-years. Statewide,
  crashes 409,838 to 409,839 in 2023, 417,177 to 417,178 in 2024 and 402,717
  to 402,731 in 2025; people killed 4,272 to 4,273 in 2023 and 3,490 to 3,491
  in 2025; people injured 232,097 to 232,109 in 2025. The `acs_*` columns are
  unchanged.

Both junction files also gain three columns, `crashes_2023`, `crashes_2024`
and `crashes_2025`:

- **Definition:** the junction's `crashes`, split by the year of the CCRS
  Crashes file each crash was read from. The three add up to `crashes` in
  every row. No crash at a published junction has a crash date in a year other
  than its file's. 2025 is provisional, as everywhere in the dataset.
- **Where:** in both junction files, after `injury_or_fatal_crashes` and
  before `latitude`.
- **From:** the 2026-12-17 CCRS Crashes files, checked against
  SOURCE-MANIFEST.md. The generator refused to write unless,
  for every junction in both files, the crashes it matched and the people
  killed in them equalled the published `crashes` and `killed` exactly, and
  the years added up to `crashes`. All did.
- **Why:** these are the per-year counts the publisher's intersection tables
  show. They are now in the deposit, so the DOI covers them.

`data/california-crash-data.csv` gains no column; it already carries one row
per county per year.

In `data/california-junctions.csv`: 48,142 crashes in 2023, 48,493 in 2024 and
44,836 in 2025. In `data/california-junctions-under-10.csv`: 62,272, 62,025
and 57,532.

## 3.1.0 — 2026-12-15: crashes involving an injury or a death

**No row is added or removed, and no value published in v3.0.0 changes.** All
three tables keep their rows, in the same order, with identical values in every
v3.0.0 column. Each gains one column, `injury_or_fatal_crashes`:

- **Definition:** crashes involving an injury or a death, that is, crashes
  where `NumberInjured` or `NumberKilled` is greater than 0. It counts crashes,
  as `fatal_crashes` does, not the injured or the killed. The State publishes
  a few rows with a negative count (v3.0.0's changelog lists them); a negative
  count is not greater than 0.
- **Where:** in both junction files, after `fatal_crashes` and before
  `latitude`. In the county table, after `motorcycle_involved_crashes` and
  before the `acs_*` columns.
- **From:** the same 2026-12-15 CCRS Crashes files v3.0.0 was built from,
  restored from the archive and checked against SOURCE-MANIFEST.md. The
  generator refused to write unless, for every junction in both files, the
  crashes it matched and the people killed in them equalled the published
  `crashes` and `killed` exactly. All did.

Statewide, crashes involving an injury or a death: 167,358 in 2023, 171,978 in
2024 and 168,725 in 2025. The county rows sum to 167,358, 171,967 and 168,712:
the difference is crashes whose county code is not usable, which no county row
counts (11 in 2024, 13 in 2025). 2025 is provisional.

7,551 of the 7,589 junctions, and 45,825 of the 83,859 under-10 junctions, have
at least one such crash.

## 3.0.0 — 2026-12-15: every table rebuilt on the 2026-12-15 CCRS files

**All three tables are rebuilt on the CCRS files the State re-published on
2026-12-15.** This is the refresh earlier versions held back: the counts of
2023 to 2026 moved in the State's files, so every published count can move,
and the major version says so. The capture is archived with its SHA-256 sums
(SOURCE-MANIFEST.md). Complete years: 2023 to 2025. The partial year, 2026,
now runs through November.

**No published junction moves.** Every junction in v2.9.0 is in v3.0.0 at its
published location (the same latitude and longitude) and the same location check; its
counts are the new files'. In the junction table 14 junctions' counts
changed and 7,571 did not; in the under-10 file 34 changed and 81,785 did not.

**The junction table grows from 7,585 to 7,589 rows.** 3 junctions reached
10 crashes and move up from the under-10 file. 1 is a pairing with
10 or more crashes that passes the location check from the same Census answer
it had before, and was never published. Held back, and not listed: 6 pairings
that are each the same corner as a junction already in the table (the v2.4.0
rule), and 2 in Corona where the State spells one road two ways ("Py" and
"Pkwy"), which this version does not yet join: "Hidden Valley Py & Via Blairo"
and "Foothill Py & Rimpau Av". The fix to the road-name matching waits for its
own version.

**The under-10 file grows from 81,820 to 83,859 rows.** 81,816 rows are carried;
3 moved up to the junction table and 1 is gone because its crash is no longer
in the State's files.

- **2,031 rows are added because they pass under the current road-name
  library**. 3 pairings with 10 or more crashes pass for the same reason: the
  one added to the junction table, and the two Corona pairings held back above.
  They are not new crashes: each passes the location check from the same Census
  answer, on the old files as on the new, and earlier versions re-judged only
  the pairings that had passed. This is a reason of its own, not part of the
  refresh.
- 12 rows are new in the State's files.
- One junction's most-used spelling changed in the State's files: it was
  "N Nopal St & Union Av" and is now "N Nopal St & Union Ave".

Left out of the under-10 file, by name, with the reason: two state-route
spellings whose other spellings were set aside, so their counts would be too
low; and three junctions with a death in the crash file that the person file
does not match, one of them new (Beverly Hills, where the 2026-12-15 file gives
`NumberKilled` as -1).

**The State's sums are kept.** A few crash rows carry a number killed or
injured below zero: 1 `NumberInjured` row in 2024, 2 `NumberKilled` rows in 2025 and 2 `NumberInjured` rows in 2025. They count as the State published them, county
totals included.

**The person-level columns.** The State re-issued its 2025 Parties file
(a new resource on the portal); this version reads it, and the earlier copy
stays archived. At 16 crashes in the junction table and 24 in the
under-10 file, the person file does not yet match the crash file, so they are
left out of the person columns, and those columns at their junctions may count
too few until the State files the missing person rows. Their Collision Ids are
listed in the website repository (`research/e0/person-check/`).

**Duplicate records.** The State's files can hold more than one record for
what looks like one crash. This version counts every record as published and
merges none. No count is given until the rule for spotting a pair is written
out in full.

`california-crash-data.csv`: every county's crash columns are rebuilt on the
new files; the `acs_*` columns are carried unchanged from v2.7.0.

## 2.9.0 — 2026-12-15: the under-10 file extended to the same places as the junction table

**37,786 rows are added to `data/california-junctions-under-10.csv`, and no
published value changes.** Every v2.6.1 row of that file is in v2.9.0 with the
same values; the file grows from 44,034 to 81,820 rows.

Until this version the file held only the 193 cities the dataset read before
v2.3.0. It now covers the same places as the junction table: 12,156 junctions
are added in other cities and 25,630 in unincorporated areas, listed with city
`Unincorporated` and their county. Each passed the same location check as the
junction table; a junction outside any city passed the county check (the Census
match names both roads, falls in the crash reports' county, and sits within 50
metres of their location). Pairings whose crash reports carried no map
coordinate were not checked.

Pairings checked in this extension and left out, by reason: 23,651 had no
location from Census; 20,920 had an echoed address that did not name both
roads, or did not name the city for a junction in one; 1,492 were outside any
city and Census's first match was in another county; 27,112 had two sources
more than 50 metres apart; 9 were refused by Census for their road names; 1 was
one spelling of a state-route junction whose other spellings were set aside;
and 1 had deaths in the crash file that the person file does not match. No
total and no share is given.

Every added row reproduces its crashes, killed and injured from the CCRS files
retrieved 2026-11-10, and its pedestrian and cyclist columns from the person
files retrieved 2026-12-10; deaths reconcile crash by crash.

`california-junctions.csv` and `california-crash-data.csv` are byte-identical
to v2.8.0.

## 2.8.0 — 2026-12-14: 38 Riverside junctions under a named exception to the location check

**38 rows are added to `data/california-junctions.csv`, all in the city of
Riverside, and no published value changes.** Every v2.7.0 row is in v2.8.0 with
the same values; the table grows from 7,547 to 7,585 rows.

**Why.** Riverside's crash reports place many junctions at one of two points.
The second is a rotation of the first by about 0.67 degrees, a median of 138 m
away. Where that second point carries the crash reports' median location, the
two sources disagree by more than 50 m although Census sits on the junction, so
the check rejected them.

**The exception is a named list, scoped to the city of Riverside.**
- 41 junctions were named. Columbia Ave & E La Cadena Dr is left out: its Census
  point matched W La Cadena Dr, 157 m from the junction. 40 are on the list.
- On each, the Census point is within 50 m of where OpenStreetMap puts the
  junction (median 4 m, largest 30 m). Indiana Ave & Mary St has no OpenStreetMap
  node on both roads; its Census point is 0 m and 7 m from the two roads.
- Two listed junctions have no crash-report point near the Census point, only
  the far one: Hemet St & Tyler St and Indiana Ave (N) & Tyler St.
- Two are not added because each is the same corner as a junction already in
  the table under another name (within 10 m): Jackson St & Van Buren Blvd
  (listed as Cypress Ave & Van Buren Blvd) and Hole Ave & La Sierra Ave (listed
  as La Sierra Ave & Pierce St).
- Each row sits at its Census point. No junction outside the city of Riverside
  is added this way.

Every added row reproduces its crashes, killed and injured from the CCRS files
retrieved 2026-11-10, and its pedestrian and cyclist columns from the person
files retrieved 2026-12-10; deaths reconcile crash by crash.

`california-junctions-under-10.csv` and `california-crash-data.csv` are
byte-identical to v2.7.0.

## 2.7.0 — 2026-12-13: Census commuting and vehicle columns on the county table

**No row is added and no published value changes.** Every v2.6.1 row of
`data/california-crash-data.csv` is in v2.7.0 with the same values, in the same
order. The county table gains sixteen columns, after
`motorcycle_involved_crashes`: eight U.S. Census Bureau estimates and the
margin of error of each.

| Columns | What they count |
|---|---|
| `acs_workers_16_plus` | Workers 16 years and over (B08301, line 1). |
| `acs_commute_car_truck_van`, `acs_commute_public_transit`, `acs_commute_motorcycle`, `acs_commute_bicycle`, `acs_commute_walked` | Of those workers, the ones whose means of transportation to work was car, truck or van (line 2), public transportation excluding taxicab (line 10), motorcycle (line 17), bicycle (line 18), or who walked (line 19). |
| `acs_households`, `acs_households_no_vehicle` | Households, and households with no vehicle available (B08201, lines 1 and 2). Households, not vehicles: the table has no vehicle total and none is computed. |
| each `_moe` | The published margin of error, at the Census Bureau's 90 percent level. |

**Source.** American Community Survey 5-year estimates, 2020-2024 (the newest
5-year release on 2026-12-13; the 2021-2025 release was not out), tables
B08301 and B08201, from the Census Bureau's table-based Summary File,
retrieved 2026-12-13. SHA-256 of every downloaded file in the site
repository's research/sources/acs-2024-5yr/SOURCES.md.

**One estimate per county, the same on each year's row.** The ACS columns
describe 2020-2024 as a whole. They are not a count for the row's year, and
the crash counts beside them are not adjusted by them. They are there so a
user can build a denominator; the dataset builds none.

**Joined by county FIPS code.** Each county's ACS row is found by its name and
its FIPS code, which must equal 2 x the CCRS county code - 1. All 58 counties
joined; no cell is blank. A cell the Census Bureau publishes no number for
would be blank, never 0.

`california-junctions.csv` and `california-junctions-under-10.csv` are
byte-identical to v2.6.1.

## 2.6.1 — 2026-12-11: the under-10 file, as v2.6.0 meant to deposit it

**A correction; no row changes.** The Zenodo record for v2.6.0
(10.5281/zenodo.25076894) was published without
`data/california-junctions-under-10.csv`, the file that version was released
to add. The release script listed the files to upload before the release was
committed, so a file new in that release was skipped. The script now lists
files that are not yet committed as well. v2.6.1 deposits the file.

Every data row of all three files is identical to v2.6.0 as published in this
repository and on the Hugging Face and Kaggle mirrors. The under-10 file's
header changes in two lines, to name v2.6.1, the first version on Zenodo to
carry it. `california-junctions.csv` and `california-crash-data.csv` are
byte-identical to v2.6.0. Use v2.6.1, or the concept DOI, for the under-10
file; the v2.6.0 Zenodo record does not have it.

## 2.6.0 — 2026-12-11: junctions with 1 to 9 reported crashes, not ranked

**A new file; no published value changes.** `data/california-junctions-under-10.csv`
lists 44,034 surface-street junctions with 1 to 9 reported crashes in
2023-2025, in 191 of the 193 cities the dataset read before v2.3.0, in 30
counties. `california-junctions.csv` and `california-crash-data.csv` are
byte-identical to v2.5.0.

**The same check.** Each row passed the rule every ranked junction passed: the
Census geocoder's echoed address names the city and both roads, and the crash
reports' own coordinate is within 50 metres; no Google geocoding. The two
sources agreed to within 11 metres at the median junction and 35 metres at nine
in ten. The rows were checked again against the v2.5.0 road-name library before
publication: 24 that had passed under the older library fail under the current
one and are left out.

**The same columns.** Crashes, killed and injured, the v2.1.0 mode columns and
the v2.5.0 person-level counts, each reproduced from the 2026-11-10 CCRS
Crashes files and the 2026-12-10 InjuredWitnessPassengers files before it was
written; the build stops if any figure does not reproduce. Two rows that
passed the location check are left out: one whose road field names two roads,
and one whose death in the crash file has no row in the person file, so its
deaths do not reconcile.

**Not ranked, and not complete.** Rows are listed by county, city and road
names. Only the 193 cities read before v2.3.0: no unincorporated area and no
other city. Pairings whose crash reports carried no map coordinate were not
checked. Counts of pairings left out, by reason, are in the README. One corner
can appear under more than one spelling, sometimes once in each junction file;
the dataset does not merge them.

## 2.5.0 — 2026-12-10: two counts of people hurt in pedestrian and bicycle crashes

**No row is added and no published value changes.** Every v2.4.0 row is in
v2.5.0 with the same values, in the same order. The junction table gains eight
columns, after `bicycle_crashes`:

| Columns | What they count |
|---|---|
| `killed_in_pedestrian_crashes`, `injured_in_pedestrian_crashes`, `killed_in_bicycle_crashes`, `injured_in_bicycle_crashes` | Everyone killed or injured in the junction's crashes involving a pedestrian (MotorVehicleInvolvedWithCode B) or a bicycle (G), as the crash file counts them. Drivers and passengers in those crashes are counted too. |
| `pedestrians_killed`, `pedestrians_injured`, `cyclists_killed`, `cyclists_injured` | Only the people the CCRS person file (InjuredWitnessPassengers, joined on CollisionId) records as a Pedestrian or a Bicyclist, in any crash at the junction. |

The two can differ: a death in a pedestrian crash can be a driver's, and a
pedestrian can be hurt in a crash not flagged as a pedestrian crash.

**Killed and injured.** Killed is ExtentOfInjuryCode Fatal. Injured is any other
non-blank code, including possible injury and complaint of pain, the same
breadth as the crash file's NumberInjured. The CCRS layout lists four values;
the files also carry three it does not list (ComplaintOfPainInactive,
OtherVisibleInactive, SevereInactive), counted as injured.

**Every crash was checked.** The build stops unless every junction reproduces
its published crashes, killed, injured, pedestrian_crashes and bicycle_crashes,
and unless, in every crash, the person file's deaths equal the crash file's.
They are equal in every crash. Injuries differ between the two files in 70
crashes; they are listed, not adjusted. A repeated person row is removed only
where the crash file shows it is extra (319 rows in 73 crashes). 15 crashes
whose person rows still outnumber their casualties add nothing to the second
set. 2 crashes record an injury and have no person rows. (140,885 crashes at
the 7,547 junctions.)

**Sources.** The 2026-11-10 Crashes files the table was built from, and the
InjuredWitnessPassengers files retrieved 2026-12-10, a month later; SHA-256 in
the site repository's research/mode-measures/SOURCE-MANIFEST.md.

## 2.4.0 — 2026-12-10: the near misses checked again, 131 junctions added

**No row published in v2.3.0 changed.** All 7,416 rows are in v2.4.0 with
identical values in all eleven columns, and in the same order relative to each
other. 131 rows are added, so `data/california-junctions.csv` has 7,547. The
county table is byte-identical to v2.3.0, and its header still says v2.0.0, the
version that last built it.

**What was checked again.** Of the pairings with 10 or more crashes that
v2.2.0 and v2.3.0 rejected, 973 had a coordinate on the crash records and were
rejected because the US Census geocoder found no location or because the
address it echoed did not name the city (or, outside any city, the county) and
both roads. Nothing else was checked again: a pairing with no coordinate on the
crash records has no second source, and one whose two sources are more than 50
metres apart is a disagreement. Both stay out.

**The rule did not change; two inputs did.** The table of written forms the
echoed address is matched with gained more forms of the same kind as Vista and
Vis: written-out ordinals (Seventh and 7th), numbered routes (Rt 46, State Rte
46, US Hwy 395), county roads (County Road 27 and Co Rd 27), names written
joined or split (Baseline and Base Line, Mc Henry and McHenry), Paseo and Pso, a
road named only East or North, and six
misspellings read one by one. A
neighborhood or postal name in place of the city still does not match. Where
Census had found no location, it was asked once more, with the roads in the
other order and in the other spellings the crash records use, and its first
answer was the one checked. Google's geocoder was not called.

| | In the 193 cities | Unincorporated | Other cities |
|---|---|---|---|
| Checked again | 366 | 483 | 124 |
| Published | 73 | 46 | 12 |
| Passed, but the same corner as a junction already in the table | 3 | 4 | 0 |
| Census found no location | 145 | 326 | 71 |
| The echoed address did not match | 134 | 88 | 38 |
| Census's match was in another county | 0 | 1 | 0 |
| The two sources more than 50 metres apart | 11 | 18 | 3 |

**Seven held back.** Seven pairings passed but are each the same corner as a
junction already in the table under another name. Five are another spelling of
a published junction (for example "Gerhart Ave & Whittier Blvd (5700 Block)"
beside the published "Gerhart Ave & Whittier Blvd", and "Dewolf Avenue &
Jensen Avenue" beside "De Wolf Avenue & Jensen Avenue"). Two are corners where
a road changes its name, so the crash reports name the corner two ways and
both pairings passed: Ayala Dr becomes Cedar Ave at Baseline Rd in Rialto, and
Sylvan Ave becomes Standiford Ave at Mc Henry Ave in Modesto. There the pairing
with more crashes is published and the other is held back. A pairing is held
back when its road names reduce to the same names as another row in the same
place, or when its point is within 10 metres of another row's point in the same
place. Adding these would list one corner twice, and folding them into a
published row would change that row, so they are not in v2.4.0. Where a corner
is named two ways, its row counts the crashes filed under its own pairing only.

**What the table includes and what it leaves out.** Surface-street junctions
with 10 or more reported crashes in 2023-2025, each at a location that passed
the check. It leaves out freeways and ramps, junctions with fewer than 10
crashes, and junctions whose location could not be confirmed: of the 11,376
pairings checked, 7,547 are published, 1,436 had no location from Census, 829
had an echoed address that did not match, 630 had two sources more than 50
metres apart, 891 had no coordinate on the crash records, 36 were matched in
another county, and 7 are the same corner as a junction already in the table.
These are counts of road pairings, not of crashes.

## 2.3.0 — 2026-12-10: every city and the unincorporated areas, 1,611 junctions added

**No row published in v2.2.0 changed.** All 5,805 rows are in v2.3.0 with
identical values in all eleven columns, and in the same order relative to each
other. 1,611 rows are added, so `data/california-junctions.csv` has 7,416. The
county table is byte-identical to v2.2.0, and its header still says v2.0.0, the
version that last built it.

**Why rows were missing.** Up to v2.2.0, the junction table read only the 193
cities with at least ten junctions of ten or more reported crashes. Crashes in
other cities, and crashes outside any city, were never read. v2.3.0 reads them,
under the same floor of 10 crashes.

**A junction outside any city.** CCRS gives such a crash the City Name
"Unincorporated" and a County Code, and no place name. The `city` column says
`Unincorporated` and the `county` column places it. No community name is
given. 1,369 of the added rows are unincorporated, in 40 counties; 242 are in
94 other cities.

**How they were checked.** The rule every pairing has been checked under since
v2.0.0: a US Census geocoder point, an echoed address naming the city and both roads, and
the coordinate on the crash records within 50 metres. Google's geocoder was not
called. A junction outside any city has no city to check against, so for those
the Census match had to name both roads and fall in the same county as the
crash records.

| | Unincorporated | Other cities |
|---|---|---|
| Checked | 2,179 | 555 |
| Published | 1,369 | 242 |
| Census found no location | 348 | 107 |
| The echoed address did not match | 135 | 55 |
| Census's match was in another county | 36 | 0 |
| The two sources more than 50 metres apart | 291 | 56 |
| No coordinate on the crash records | 0 | 95 |

All 133 pairings with no coordinate on the crash records were in other cities,
and none of them could pass: that is the cost of the rule.

The 1,611 added junctions have 10 to 123 crashes each, 29,409 in all, over
2023-2025. Their two sources agree to a median of 8 metres. The three v2.1.0
columns were computed for them the same way: the generator refused to write
unless every one of the 7,416 junctions reproduced its published `crashes` and
`killed` from the CCRS files, an unincorporated row by City Name
"Unincorporated" and its County Code. All 7,416 did. 511 of the added
junctions have at least one pedestrian-involved crash, 509 at least one
bicycle-involved crash, and 200 at least one fatal crash.

**A junction's count follows the road names.** Some crash records carry
mistyped coordinates, such as a point moved by exactly a tenth of a degree. A
junction's count is the records naming its two roads in its place, not the
records whose coordinates fall near it.

The crash files are the same 2026-11-10 CCRS files v2.0.0 was built from;
their SHA-256 hashes are in SOURCE-MANIFEST.md.

**Shared points.** 25 more points now carry two or more rows (127 in all,
against 102 in v2.2.0). No row was merged.

The junction CSV header names v2.3.0 and its generation date, 2026-12-10, and
says what `Unincorporated` means.

## 2.2.0 — 2026-12-10: the per-city cap removed, 1,388 junctions added

**No row published in v2.1.1 changed.** All 4,417 rows are in v2.2.0 with
identical values in all eleven columns, and in the same order relative to each
other. 1,388 rows are added, so `data/california-junctions.csv` has 5,805. The
county table is byte-identical to v2.1.1, header included, and its header
still says v2.0.0, the version that last built it.

**Why rows were missing.** From v2.0.0 to v2.1.1, only the 50 pairings with
the most crashes in each city were checked. In 51 cities, 2,810 more pairings
had 10 or more crashes and were not checked for those versions. v2.2.0 has no
cap.

**Not all of them are new to the dataset.** 43 of the 1,388 were published in
v1.x and left in v2.0.0, when they fell below the cap. They return under
v2.0.0's confirmation rule, not v1's.

**How they were checked.** The same rule as every pairing checked since
v2.0.0: a US Census geocoder point, an echoed address naming the city and both
roads, and the coordinate on the crash records within 50 metres. Google's
geocoder was not called. Of the 2,810:

| | Pairings |
|---|---|
| Published | 1,388 |
| Census found no location | 220 |
| The echoed address did not match | 304 |
| The two sources more than 50 metres apart | 185 |
| No coordinate on the crash records | 713 |

The 1,388 added junctions are in 47 cities and have 10 to 29 crashes each,
18,586 in all, over 2023-2025. Their two sources agree to a median of 12
metres. The three v2.1.0 columns were computed for them the same way: the
generator refused to write unless every one of the 5,805 junctions reproduced
its published `crashes` and `killed` from the CCRS files. All 5,805 did. 610
of the new junctions have at least one pedestrian-involved crash, 494 at
least one bicycle-involved crash, and 131 at least one fatal crash.

The crash files are the same 2026-11-10 CCRS files v2.0.0 was built from;
their SHA-256 hashes, checked again before this build, are in
SOURCE-MANIFEST.md. The earlier manifest, which also covers the 2026-09-02
files and the parties files the county table was built from, is kept as
SOURCE-MANIFEST-HISTORY.md.

**Shared points.** 23 more points now carry two or more rows (102 in all,
against 79 in v2.1.1). Such a point is one corner written two ways in the
crash records, for example with and without an E or W prefix, so its crashes
are split between the rows. 19 of the 23 are new rows only; 4 add a new row
beside a v2.1.1 row. No row was merged.

The junction CSV header names v2.2.0 and its generation date, 2026-12-10.

## 2.1.1 — 2026-12-05: wording corrections, no data change

**No figure changed.** Every row of both tables is identical to v2.1.0. This
release corrects wording only, taken from the website's methodology page, which
METHODOLOGY.md names as canonical:

- **SWITRS.** It said SWITRS "closed to public access and CCRS replaced it".
  It now says that since 2015 the CHP has submitted crashes electronically
  through CCRS, and that TIMS is built on SWITRS records.
- **Junction locations.** It said the crash records name roads and a city,
  "not a point". The records do carry the officer's coordinates; they can be
  wrong, which is why each location is geocoded and confirmed by a second
  source. The sentence now says so.
- **Count noise.** It spoke of "a given two-year window", but the tables cover
  three years. It now describes the spread of a count from one period to the
  next.
- **Junction CSV header.** It said the three v2.1.0 columns cover "complete
  years only", next to "The most recent year is provisional". They cover
  2023–2025 together, the last year provisional, and the header now says that.
  The header also names v2.1.1.

The county CSV is byte-identical to v2.1.0, header included. Its header still
says "Dataset version 2.0.0": each file names the version that last built that
table, and the county table was last built in v2.0.0.

## 2.1.0 — 2026-12-05: three columns added to the junction table

**No figure published in v2.0.0 changed.** The same 4,417 rows, in the same
order, carry identical values in all eight v2.0.0 columns. The county table is
byte-identical to v2.0.0, header included.

`data/california-junctions.csv` gains three columns, after `injured`:

- `pedestrian_crashes`: crashes at the pairing where `MotorVehicleInvolvedWith`
  is `B - Pedestrian`, the crash-level field on the CHP report.
- `bicycle_crashes`: crashes where `MotorVehicleInvolvedWith` is `G - Bicycle`.
- `fatal_crashes`: crashes where `NumberKilled` is greater than 0. It counts
  crashes, not people; `killed` counts people.

They were computed from the same 2026-11-10 CCRS crash files v2.0.0 was built
from, restored from the private archive and checked against the SHA-256 hashes
in SOURCE-MANIFEST.md. The generator refused to write unless, for every one of
the 4,417 junctions, the crashes it matched and the people killed in them
equalled the published `crashes` and `killed` exactly. All 4,417 did.

2,290 junctions have at least one pedestrian-involved crash, 2,083 at least one
bicycle-involved crash, and 475 at least one fatal crash.

## 2.0.0 — 2026-12-04: the junction table, rebuilt

**The junction table is rebuilt under the corrected freeway rule. Two things
about it must be read before citing this version: the counts come from a newer
export, and the new rows were confirmed under one rule that differs from how
v1's rows were confirmed.** The county table is unchanged from v1.1.1: all 174
rows are byte-for-byte identical, and only its header comments differ.

### What changed

`data/california-junctions.csv` has 4,417 rows (v1: 4,272).

- **The corrected freeway rule.** A road name counts as a freeway only with a
  route designator and a number, written either way, or an explicit freeway word
  such as ramp or connector. A road named Highway or Hwy with no number is a
  surface street. So Sierra Hwy, Pacific Coast Hwy, Imperial Hwy and Arrow Hwy
  junctions can now be ranked. v1 was built with the earlier rule, which treated
  them as freeways and missed "Interstate 5 Southbound" written out in full.
- **The same cap.** The 50 pairings with the most crashes in each city, each with
  at least 10 crashes.
- **203 junctions in, 58 out.** 57 of the 58 were pushed below the 50-per-city
  cap by highway-named arterials the corrected rule lets in. One, Oakland
  7th St & Jackson St, left the new export's ranking on its own.
- **4,214 junctions carry over from v1** on the locations v1 published.

### Caveat 1: the counts come from the 2026-11-10 export

v1's junction table was generated from the CCRS files retrieved on 2026-09-02.
This version uses the files retrieved on **2026-11-10** (the same retrieval as the
county table since v1.1.0; hashes in SOURCE-MANIFEST.md). The November files
include reports filed late for 2023 to 2025.

- **69 carried junctions re-count, all upward:** 53 by one crash, the largest by
  eight. None went down.
- The base grows: 756,479 crash rows in the covered cities (v1: 749,581), and
  263,520 excluded as freeway or ramp (v1: 261,602).

The State portal re-published the CCRS files again on 2026-12-04. That
re-publish is **not** in this version.

### Caveat 2: one rule for every new row, and v1's rows stand

Every pairing not already published in v1 had to pass the same test: a US Census
geocoder answer whose echoed address names the city and both roads, and the
coordinate on the crash records themselves within 50 metres of the Census point.
**Google's geocoder was not called.** A pairing whose crash records carry no
coordinate has no second source and is not published.

v1's published junctions stand as published, with v1's confirmations. v1 used
Google's geocoder as a second source where the crash records had no coordinate,
and as a tie-breaker when the crash records and Census disagreed. **1,061 rows
in this version rest on a Google check made for v1.** No row added in this
version does.

1,618 pairings were checked under the one rule: the 209 newly eligible under the
corrected rule, and 1,409 that v1's rule also selected but v1 did not publish.
203 passed (12.5%). That rate is low by design: these are the pairings v1 could
not confirm or never tried, checked without the third source that rescued some
of them the first time. Rejections:

| Reason | Pairings |
|---|---|
| No location returned by Census | 762 |
| Echoed address did not name the city and both roads | 472 |
| Census and the crash records more than 50 m apart | 98 |
| No coordinate on the crash records | 83 |

The echoed address is matched with a short table of abbreviated forms (Vista and
Vis, Point and Pt, Mount and Mt, Fort and Ft, Camino and Cam, Calle and Cll),
which recovered 97 pairings a letter-for-letter match would have rejected.

Across all 5,832 pairings in this version's worklist, 4,417 are published
(75.7%; v1: 4,272 of 5,692, 75.1%). Median agreement between the two sources is
9 metres, and nine in ten are within 26 metres, the same as v1.

v1 stays citable at its own DOI. Nothing in it was changed.

## 1.1.1 — 2026-12-03: the firm's name and address (rename only)

The firm that compiles this dataset was renamed from Slick Nick Law to **The
Accident Line**, and its site moved from slicknicklaw.com to
**theaccidentline.com**. This commit changes the name and the links in
`README.md`, `CITATION.cff`, `.zenodo.json`, `METHODOLOGY.md`,
`SOURCE-MANIFEST.md` and the CSV comment headers, which are copied byte for
byte from the files the site serves. **No data row changed.** The licence is
unchanged; attribute *The Accident Line*. Historical entries below keep the
name they were written under.

## v1.1.0 — 2026-11-11

**The county table is rebuilt from a newer CCRS retrieval. The junction table
is not, and that is the thing to read before citing this version.**

### What changed

`data/california-crash-data.csv` — rebuilt from CCRS exports retrieved
**2026-11-10**. 174 rows, unchanged in shape. Against v1.0.0:

| Year | Crashes | Killed | Injured |
|---|---|---|---|
| 2023 | 409,822 → 409,834 (+12) | +2 | +4 |
| 2024 | 417,129 → 417,155 (+26) | +0 | +5 |
| 2025 | 401,550 → 402,413 (**+863**) | **+89** | **+497** |

This is late reporting, not a correction. CHP reports reach CCRS for 12 to 18
months after the crash, so the most recent complete year in any export is
incomplete however complete the file looks. 2025 moving by 863 while 2023 and
2024 moved by 12 and 26 is that effect, measured.

**Motorcycle counts did not move in any year, including 2025.** That is
expected, and the reason is below.

### What did not change

`data/california-junctions.csv` — **all 4,272 rows are byte-for-byte identical
to v1.0.0.** Not one junction was added, dropped, or re-counted. Only the
header comments differ.

The junction rankings were generated on **2026-09-02** and were not regenerated
for this version. From v1.1.0 the junction CSV states that generation date in
its own header, so the two files in this release can no longer be read as
sharing one retrieval date — they do not.

**If you are citing junction rankings, you are citing the 2026-09-02 data
whether you cite v1.0.0 or v1.1.0.** If you are citing county or statewide
totals, the version matters.

### A mixed input, disclosed

One of the seven raw exports behind this version is **not** from the 2026-11-10
retrieval. `parties_2025.csv` was **withdrawn from the state portal** between
2026-09-02 and 2026-11-10 and no longer exists upstream. It was restored from
this project's R2 archive of the September snapshot, and is byte-identical by
SHA-256 to the file v1.0.0 was built from.

`motorcycle` is defined from the Parties file, so 2025 motorcycle counts in
this version rest on September party records joined to November crash records.
The join is on Collision Id, and 2025 party records are not revised by a
re-publish of the crash file, so this is defensible — but it is a mix, and the
unchanged motorcycle counts above are its visible signature.

`SOURCE-MANIFEST.md` records bytes and SHA-256 for all seven inputs. All seven
are archived and have been restored from the archive and hash-verified, so this
version is reproducible.

### Not changed in this release

The licence (CC BY 4.0, from v1.0.0 onward), the methodology, the data
dictionary, and the column layouts.

## v1.0.0 — 2026-09-09

**Initial publication of the dataset repository.**

- `data/california-junctions.csv` — 4,272 rows, regenerated from source before
  publication and byte-identical to the copy served by slicknicklaw.com.
- `data/california-crash-data.csv` — 174 rows, the committed artifact copied
  unchanged. Its generator consumes the raw multi-gigabyte CCRS exports, which
  are retrieved by hand and not committed, so it was not regenerated here.
- Methodology, data dictionary and citation metadata.

### Licence: an initial grant, not a change of terms

This release grants **CC BY 4.0** over the compilation. It is the **first**
licence this dataset has carried, and it is granted here as an initial grant.

Copies of these CSVs published on slicknicklaw.com before v1.0.0 carry the
header *"Public domain source data. Citation requested, not required: Slick Nick
Law."* That statement is not withdrawn and does not apply retroactively in
either direction: **anything published before v1.0.0 stays under the terms it
was published with**, and CC BY 4.0 applies from the deposited v1.0.0 onward.

The reasoning is recorded rather than left implicit. A permissive statement is
not a licence anyone can rely on being withdrawn, so treating CC BY as a
*restriction added later* would misdescribe what happened. Nobody who already
holds an earlier copy loses anything.

CC BY 4.0 was chosen because attribution is the mechanism this dataset depends
on: it is published to be republished, and a citation that carries a link back
is the whole return. A header saying citation is not required gets a dataset
used and not linked.

### Not yet done

Tagged and released 2026-09-09; Zenodo mints the DOI from this release. The DOI
is added to `README.md` and `CITATION.cff` in a commit **after** this tag, so
it is not inside the archived v1.0.0 snapshot — a DOI cannot be embedded in the
artifact it identifies. Cite the concept DOI, which always resolves to the
newest version.
