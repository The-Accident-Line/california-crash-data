# Data dictionary

Three tables and one crosswalk. All are UTF-8 CSV with a leading comment block; lines beginning
`#` are commentary and are not data. The column header is the first
non-comment line.

## `data/california-junctions.csv` — 8,661 rows

One row per road pairing, per city, or per county for a pairing outside any city (v2.3.0).

| Column | Type | Definition |
|---|---|---|
| `city` | text | City named on the CHP report, or `Unincorporated` (the report's own value) for a junction outside any city, which the `county` column then places. `Unincorporated` from v2.3.0. |
| `county` | text | County, resolved from the CCRS numeric county code — see METHODOLOGY.md. |
| `roads` | text | The two roads in the pairing. A pairing counts crashes naming the same two roads in the same city (or, outside any city, the same county), in either order. |
| `crashes` | integer | Count of CCRS crash records for the pairing. |
| `killed` | integer | Sum of `NumberKilled` over those records. |
| `injured` | integer | Sum of `NumberInjured` over those records. |
| `pedestrian_crashes` | integer | Count of those records where `MotorVehicleInvolvedWith` is `B - Pedestrian`, the crash-level field on the CHP report. Added in v2.1.0. |
| `bicycle_crashes` | integer | Count of those records where `MotorVehicleInvolvedWith` is `G - Bicycle`. Added in v2.1.0. |
| `killed_in_pedestrian_crashes` | integer | Sum of `NumberKilled` over the pairing's pedestrian-involved records (`B`). It counts everyone killed in those crashes, not only pedestrians: drivers and passengers too. It is not the number of pedestrians killed. Added in v2.5.0. |
| `injured_in_pedestrian_crashes` | integer | Sum of `NumberInjured` over the same records. Everyone injured in those crashes, not only pedestrians. Added in v2.5.0. |
| `killed_in_bicycle_crashes` | integer | Sum of `NumberKilled` over the pairing's bicycle-involved records (`G`). Everyone killed in those crashes, not only cyclists. It is not the number of cyclists killed. Added in v2.5.0. |
| `injured_in_bicycle_crashes` | integer | Sum of `NumberInjured` over the same records. Everyone injured in those crashes, not only cyclists. Added in v2.5.0. |
| `pedestrians_killed` | integer | People in the CCRS `InjuredWitnessPassengers` file, joined on `CollisionId`, whose `InjuredPersonType` is `Pedestrian` and whose `ExtentOfInjuryCode` is `Fatal`, in any crash at the pairing. Only the pedestrian, as listed on the crash report. Added in v2.5.0. |
| `pedestrians_injured` | integer | The same, with any other non-blank `ExtentOfInjuryCode` (possible injury and complaint of pain included). Added in v2.5.0. |
| `cyclists_killed` | integer | As `pedestrians_killed`, for `InjuredPersonType` `Bicyclist`. Added in v2.5.0. |
| `cyclists_injured` | integer | As `pedestrians_injured`, for `InjuredPersonType` `Bicyclist`. Added in v2.5.0. |
| `fatal_crashes` | integer | Count of those records where `NumberKilled` is greater than 0. It counts crashes, not people: `killed` counts people. Added in v2.1.0. |
| `injury_or_fatal_crashes` | integer | Crashes involving an injury or a death: count of those records where `NumberInjured` or `NumberKilled` is greater than 0. It counts crashes, as `fatal_crashes` does. A negative count is not greater than 0. Added in v3.1.0. |
| `crashes_2023` | integer | Of `crashes`, the records read from the CCRS Crashes file for 2023. Added in v3.2.0. |
| `crashes_2024` | integer | The same, for 2024. Added in v3.2.0. |
| `crashes_2025` | integer | The same, for 2025, which is provisional. The three year columns add up to `crashes`. Added in v3.2.0. |
| `latitude` | decimal | Approximate coordinate for the junction, from the US Census geocoder. |
| `longitude` | decimal | Approximate coordinate for the junction, from the US Census geocoder. |
| `second_source` | text | What the Census location was checked against. `ccrs`: the crash records' own coordinates. `google`: Google's geocoder, checked for version 1. `openstreetmap`: OpenStreetMap's street map, for a pairing whose crash records carry no coordinate; no OpenStreetMap value is in the file. `ccrs_riverside`: the crash records' point is more than 50 metres away, and the row is published under the named Riverside exception (METHODOLOGY.md). Added in v4.1.0. |

Freeway and ramp pairings are excluded by design.

## `data/california-junctions-under-10.csv` — 80,877 rows

Added in v2.6.0; extended in v2.9.0 to the same places as the junction
table. One row per road pairing, per city, or per county for a pairing outside
any city, for a pairing with 1 to 9 reported crashes in
2023-2025 whose location the crash records' own coordinates confirmed. Not
ranked: rows are ordered by county, city and road names.

The columns, their order and their definitions are those of
`data/california-junctions.csv` above, with `crashes` between 1 and 9 and
`second_source` always `ccrs`.
`city` is `Unincorporated` for a junction outside any city, as in that table;
the `county` column places it, and no community name is given. Through v2.8.0
the file held only the 193 cities the dataset read before v2.3.0, and no row
was outside a city.

## `data/california-junctions-v3-to-v4.csv` — 91,448 rows

Added in v4.0.0 and unchanged since. Every v3.2.0 row of both junction files,
with the v4.0.0 row it became, its crashes, and its rank and county rank in
v3.2.0 and in v4.0.0. The file's own header defines its columns. v4.1.0 removes
and renames no row, so a v4.0.0 name in this file is in v4.1.0 too; the ranks
are v4.0.0's.

## `data/california-crash-data.csv` — 174 rows

One row per county per year.

| Column | Type | Definition |
|---|---|---|
| `county_code` | integer | CCRS numeric county code, 1-58. |
| `county` | text | County name, from the California Secretary of State's published county-code list. |
| `year` | integer | 2023, 2024 or 2025. |
| `crashes` | integer | Count of CCRS crash records. Rows flagged `IsDeleted` are excluded. |
| `people_killed` | integer | Sum of `NumberKilled`. |
| `people_injured` | integer | Sum of `NumberInjured`. |
| `pedestrian_involved_crashes` | integer | Crashes where `MotorVehicleInvolvedWith` is `B - Pedestrian`. |
| `bicycle_involved_crashes` | integer | Crashes where `MotorVehicleInvolvedWith` is `G - Bicycle`. |
| `motorcycle_involved_crashes` | integer | Crashes with at least one party whose `Vehicle1TypeDesc` is exactly `Motorcycle`. Motor-driven cycles and scooters of 15hp or less are a separate CCRS category and are **not** included. |
| `injury_or_fatal_crashes` | integer | Crashes involving an injury or a death: crashes where `NumberInjured` or `NumberKilled` is greater than 0. It counts crashes, as `crashes` does. A negative count is not greater than 0. A crash whose county code is not usable is in no county's row. Added in v3.1.0. |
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

**A road pairing** is not the same as an intersection. A crash record names a
primary road and a secondary road, the latter defined by CHP as "the nearest
crossed road where the crash occurred". Spelling variants of a street type or a
compass direction are treated as the same road, so "Laguna Bl" and "Laguna
Blvd" are one pairing rather than two.

**"At the crossing"** is the subset of a pairing where `SecondaryDistance` is
exactly 0 — the crash was at the crossing rather than a stated distance from it.
A blank distance is not counted, because the CHP layout does not define what
blank means.
