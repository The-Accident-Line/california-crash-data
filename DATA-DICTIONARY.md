# Data dictionary

Three tables. All are UTF-8 CSV with a leading comment block; lines beginning
`#` are commentary and are not data. The column header is the first
non-comment line.

## `data/california-junctions.csv` — 7,547 rows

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
| `latitude` | decimal | Approximate coordinate for the junction. |
| `longitude` | decimal | Approximate coordinate for the junction. |

Freeway and ramp pairings are excluded by design.

## `data/california-junctions-under-10.csv` — 44,034 rows

Added in v2.6.0. One row per road pairing, per city, for a pairing with 1 to 9
reported crashes in 2023-2025 that passed the same location check as the
junction table. Not ranked: rows are ordered by county, city and road names.
Only the 193 cities the dataset read before v2.3.0; no row is outside a city.

The columns, their order and their definitions are those of
`data/california-junctions.csv` above, with `crashes` between 1 and 9.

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
