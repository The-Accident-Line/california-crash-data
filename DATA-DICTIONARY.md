# Data dictionary

Three tables and two crosswalks, all UTF-8 CSV. From v5.0.0 the column names are the
first line of each file, and its notes are beside it, in `<the file's name>-readme.txt`.
Through v4.1.0 the notes stood above the column names, on lines beginning `#`.

## `data/california-junctions.csv` — 11,966 rows

One row per corner, per city, or per county for a corner outside any city (v2.3.0).
From v5.0.0 a corner is one row under every name its reports give it.

| Column | Type | Definition |
|---|---|---|
| `city` | text | City named on the CHP report, or `Unincorporated` (the report's own value) for a junction outside any city, which the `county` column then places. `Unincorporated` from v2.3.0. |
| `county` | text | County, resolved from the CCRS numeric county code — see METHODOLOGY.md. |
| `roads` | text | The corner's two streets, in the spelling of the reports. Where most reports add a side of the road, a block or a route number to a street's name, it is left off here. Every other name counted at the corner is in `california-junctions-older-names.csv`. |
| `crashes` | integer | Count of CCRS crash records of 2023 to 2025 that name the corner's two streets in that city (or, outside any city, that county), in either order and under any of the corner's names. |
| `killed` | integer | Sum of `NumberKilled` over those records. From v5.0.0, where a record counts nobody killed or injured and its report lists a person with an injury, the people it lists. |
| `injured` | integer | Sum of `NumberInjured` over those records, with the same rule from v5.0.0. |
| `pedestrian_crashes` | integer | Count of those records where `MotorVehicleInvolvedWith` is `B - Pedestrian`, the crash-level field on the CHP report, or, from v5.0.0, whose report lists a pedestrian among the parties or the people injured. Added in v2.1.0. |
| `bicycle_crashes` | integer | Count of those records where `MotorVehicleInvolvedWith` is `G - Bicycle`, or, from v5.0.0, whose report lists a bicyclist, a bicycle or an electric bicycle among the parties or the people injured. Added in v2.1.0. |
| `killed_in_pedestrian_crashes` | integer | Of `killed`, the people killed in the corner's pedestrian crashes. It counts everyone killed in those crashes, not only pedestrians: drivers and passengers too. It is not the number of pedestrians killed. Added in v2.5.0. |
| `injured_in_pedestrian_crashes` | integer | Of `injured`, the people injured in the same crashes. Everyone, not only pedestrians. Added in v2.5.0. |
| `killed_in_bicycle_crashes` | integer | Of `killed`, the people killed in the corner's bicycle crashes. Everyone killed in those crashes, not only cyclists. It is not the number of cyclists killed. Added in v2.5.0. |
| `injured_in_bicycle_crashes` | integer | Of `injured`, the people injured in the same crashes. Everyone, not only cyclists. Added in v2.5.0. |
| `pedestrians_killed` | integer | People in the CCRS `InjuredWitnessPassengers` file, joined on `CollisionId`, whose `InjuredPersonType` is `Pedestrian` and whose `ExtentOfInjuryCode` is `Fatal`, in any crash at the corner. Only the pedestrian, as listed on the crash report. From v5.0.0 a person listed twice counts once where the report lists more people hurt than it counts. Added in v2.5.0. |
| `pedestrians_injured` | integer | The same, with any other non-blank `ExtentOfInjuryCode` (possible injury and complaint of pain included). Added in v2.5.0. |
| `cyclists_killed` | integer | As `pedestrians_killed`, for `InjuredPersonType` `Bicyclist`. Added in v2.5.0. |
| `cyclists_injured` | integer | As `pedestrians_injured`, for `InjuredPersonType` `Bicyclist`. Added in v2.5.0. |
| `fatal_crashes` | integer | Count of those records with someone in `killed`. It counts crashes, not people: `killed` counts people. Added in v2.1.0. |
| `injury_or_fatal_crashes` | integer | Crashes involving an injury or a death: count of those records with someone in `killed` or `injured`. It counts crashes, as `fatal_crashes` does. A negative count in the State's file adds nobody. Added in v3.1.0. |
| `crashes_2023` | integer | Of `crashes`, the records read from the CCRS Crashes file for 2023. Added in v3.2.0. |
| `crashes_2024` | integer | The same, for 2024. Added in v3.2.0. |
| `crashes_2025` | integer | The same, for 2025, which is provisional. The three year columns add up to `crashes`. Added in v3.2.0. |
| `latitude` | decimal | Approximate coordinate for the junction, from the US Census Bureau: its address service (the geocoder) or, for corners added in v5.0.0, its street map. |
| `longitude` | decimal | Approximate coordinate for the junction, from the US Census Bureau: its address service (the geocoder) or, for corners added in v5.0.0, its street map. |
| `second_source` | text | What the Census location was checked against. `ccrs`: the crash records' own coordinates. `google`: Google's geocoder, checked for version 1. `openstreetmap`: OpenStreetMap's street map, for a pairing whose crash records carry no coordinate and, from v5.0.0, for most corners placed on the Census Bureau's street map; no OpenStreetMap value is in the file. `city`: the City of San Diego's own street file, for San Diego corners added in v6.0.0; no value of the City's is in the file. `ccrs_riverside`: the crash records' point is more than 50 metres away, and the row is published under the named Riverside exception (METHODOLOGY.md). Added in v4.1.0. |
| `suspected_serious_injuries` | integer | Of `injured`, the people the report lists with a serious injury: `ExtentOfInjuryCode` `SuspectSerious`, or `SevereInactive`, the State's older code. Added in v5.0.0. |
| `fatal_or_serious_injury_crashes` | integer | Count of those records with someone killed or listed with a serious injury. It counts crashes, not people. Added in v5.0.0. |
| `crashes_2016` to `crashes_2022` | integer | Seven columns. Crashes in each of those years, which no other column includes. Blank: not known. The State's files have almost no local police reports for that year, or some of that year's reports may name the streets in a way the count could not place. A blank is not a zero. Added in v5.0.0. |
| `roads_standard` | text | The streets of `roads` in one style of spelling: `Ave` for `Av`, `Avenue` and `AVE`, for example. Added in v5.0.0. |
| `other_street_names` | text | Where a street changes its name at the corner, the corner's name by the other one. Empty for most rows. Added in v5.0.0. |

Freeways and ramps are left out by design. A crash is counted when its report names the two
streets. There is no limit on how far from the corner it happened.

## `data/california-junctions-under-10.csv` — 113,491 rows

Added in v2.6.0; extended in v2.9.0 to the same places as the junction
table. One row per corner with 1 to 9 reported crashes in 2023-2025, each at a
location that passed the junction table's check. Not ranked: rows are ordered by
county, city and road names.

The columns, their order and their definitions are those of
`data/california-junctions.csv` above, with `crashes` between 1 and 9.
`city` is `Unincorporated` for a junction outside any city, as in that table;
the `county` column places it, and no community name is given. Through v2.8.0
the file held only the 193 cities the dataset read before v2.3.0, and no row
was outside a city.

## `data/california-junctions-older-names.csv` — 128,525 rows

Added in v5.0.0. For each row of v4.1.0 or v5.0.0 whose name or number of crashes changed,
and for each name in the reports that was never a row of its own, the row it is counted
in now.

| Column | Type | Definition |
|---|---|---|
| `county`, `city` | text | As in the junction files. |
| `older_name` | text | A row of v4.1.0 or v5.0.0, or a name the reports use. |
| `older_file` | text | The file the row was in. Empty for a name that was never a row. |
| `older_crashes` | integer | Its crashes of 2023 to 2025 in the version `older_version` names. Empty for a name that was never a row. |
| `file` | text | The v6.0.0 file the corner is in. Empty where the row was taken out. |
| `roads`, `roads_standard` | text | The corner, as those columns of that file give it. |
| `joined_crashes` | integer | The crashes of 2023 to 2025 of that version's rows that are now in the corner's row, added together. For a name that was never a row, those of the version that was current when the name was added. |
| `crashes` | integer | The corner's crashes in v6.0.0. |
| `change` | text | What happened: `now part of roads`, `same name, other figures`, `a name counted at roads`, or why the row was taken out. |
| `older_version` | text | `4.1.0` or `5.0.0`, the version the row is of. Empty for a name that was never a row. Added in v6.0.0. |

116,143 rows of v5.0.0 are not in this file. They have the same name and the same number of
crashes in v6.0.0. The same is true of a row of v4.1.0 that is not in it.

## `data/california-junctions-v3-to-v4.csv` — 91,448 rows

Added in v4.0.0. Its rows have not changed since. Every v3.2.0 row of both junction files,
with the v4.0.0 row it became, its crashes, and its rank and county rank in
v3.2.0 and in v4.0.0. The notes beside the file define its columns. v4.1.0 removed
and renamed no row, so a v4.0.0 name in this file is in v4.1.0 too, and
`california-junctions-older-names.csv` takes it from there to v6.0.0. The ranks
are v4.0.0's.

## `data/california-crash-data.csv` — 174 rows

One row per county per year.

| Column | Type | Definition |
|---|---|---|
| `county_code` | integer | CCRS numeric county code, 1-58. |
| `county` | text | County name, from the California Secretary of State's published county-code list. |
| `year` | integer | 2023, 2024 or 2025. |
| `crashes` | integer | Count of CCRS crash records. Rows flagged `IsDeleted` are excluded. |
| `people_killed` | integer | Sum of `NumberKilled`, and, from v5.0.0, the people a report lists where its own number leaves them out, as in the junction files. |
| `people_injured` | integer | Sum of `NumberInjured`, with the same rule. |
| `pedestrian_involved_crashes` | integer | Crashes where `MotorVehicleInvolvedWith` is `B - Pedestrian`, or, from v5.0.0, whose report lists a pedestrian. |
| `bicycle_involved_crashes` | integer | Crashes where `MotorVehicleInvolvedWith` is `G - Bicycle`, or, from v5.0.0, whose report lists a bicyclist, a bicycle or an electric bicycle. |
| `motorcycle_involved_crashes` | integer | Crashes with at least one party whose `Vehicle1TypeDesc` is exactly `Motorcycle`. Motor-driven cycles and scooters of 15hp or less are a separate CCRS category and are **not** included. |
| `injury_or_fatal_crashes` | integer | Crashes involving an injury or a death: crashes with someone in `people_killed` or `people_injured`. It counts crashes, as `crashes` does. A crash whose county code is not usable is in no county's row. Added in v3.1.0. |
| `acs_workers_16_plus` | integer | U.S. Census Bureau, American Community Survey 2020-2024 5-year estimate, table B08301 line 1: workers 16 years and over. One estimate for the county, the same on each year's row. Joined by county FIPS code. Blank if no number is published. |
| `acs_workers_16_plus_moe` | integer | Its published margin of error (90 percent). |
| `acs_commute_car_truck_van` | integer | B08301 line 2: workers whose means of transportation to work was car, truck, or van. |
| `acs_commute_car_truck_van_moe` | integer | Its margin of error. |
| `acs_commute_public_transit` | integer | B08301 line 10: public transportation (excluding taxicab). |
| `acs_commute_public_transit_moe` | integer | Its margin of error. |
| `acs_commute_motorcycle` | integer | B08301 line 17: motorcycle. |
| `acs_commute_motorcycle_moe` | integer | Its margin of error. |
| `acs_commute_bicycle` | integer | B08301 line 18: bicycle. |
| `acs_commute_bicycle_moe` | integer | Its margin of error. |
| `acs_commute_walked` | integer | B08301 line 19: walked. |
| `acs_commute_walked_moe` | integer | Its margin of error. |
| `acs_households` | integer | Table B08201 line 1: households. |
| `acs_households_moe` | integer | Its margin of error. |
| `acs_households_no_vehicle` | integer | B08201 line 2: households with no vehicle available. |
| `acs_households_no_vehicle_moe` | integer | Its margin of error. |

The `acs_*` columns are commuting and household counts, not crash counts. Each
is one 2020-2024 estimate, repeated on the county's three rows; it is not a
figure for the row's year. They are included so a user can choose a
denominator. The dataset computes no rate, ratio or share from them, and a
commuting count is not a measure of how many people walk, cycle or ride for
any purpose other than getting to work. Workers who worked from home and the
other B08301 lines are not included.

## Two definitions worth reading before you use the junction table

**A road pairing** is two road names as one crash report writes them. A crash record
names a primary road and a secondary road, the latter defined by CHP as "the nearest
crossed road where the crash occurred". Reports write one corner many ways. From
v5.0.0 a row counts every pairing that names its corner: "Laguna Bl", "Laguna Blvd"
and "Laguna Blvd (4000 Block)" are one street. Before v5.0.0 some of those were rows of
their own.

**"At the crossing"** is the subset of a pairing where `SecondaryDistance` is
exactly 0 — the crash was at the crossing rather than a stated distance from it.
A blank distance is not counted, because the CHP layout does not define what
blank means.
