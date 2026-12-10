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
  SOURCE-MANIFEST.md and SOURCE-MANIFEST-HISTORY.md)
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

In v2.0.0, every pairing not already published in v1 was checked under one rule:
the second source is the coordinate on the crash records themselves, and Google's
geocoder was not called. Junctions carried over from v1 keep v1's confirmation,
which used Google's geocoder where the crash records had no coordinate and as a
tie-breaker. CHANGELOG.md has the counts.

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

Some crash records carry mistyped coordinates, such as a point moved by exactly
a tenth of a degree, so a junction's count follows the road names on the
reports, not where each record's coordinates fall.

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
