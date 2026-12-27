california-junctions-under-10.csv

The first line of the file has the column names. These notes say what it holds.

California surface-street junctions with 1 to 9 reported crashes, 2023 to 2025.
Not ranked: the rows are in order of county, city and road names. Why counts this small are not ranked: "How precise the counts are" in the methodology.
Source: California Crash Reporting System (CCRS), California Highway Patrol.
Each location was confirmed against a second independent source, except that San Diego's rows marked city in second_source were checked against the City's street file, and the Census Bureau's lines there may come from it.
Method and limitations: https://theaccidentline.com/california-crash-data/methodology/
Freeway and ramp pairings are left out.
Coverage: the same places as california-junctions.csv, cities and unincorporated areas statewide.
Licence: CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/). Attribute "The Accident Line".
Dataset version 6.0.0. 2025 is provisional.
Cite the concept DOI, which always opens the newest version: https://doi.org/10.5281/zenodo.22669152
Version-specific: https://doi.org/10.5281/zenodo.25608008 pins v5.0.0, not this one. A DOI for 6.0.0 is minted by Zenodo on release.
Generated 2026-12-27 from the CCRS files retrieved 2026-12-17. A version may rebuild one table and not another, so trust this date over the version number.

COLUMNS
city, county: The city on the police report, or "Unincorporated" for a junction outside any city. The county column places it.
roads: The two streets, in the spelling the reports used most often.
crashes: Reported crashes, 2023 to 2025.
killed: People killed. Sum of the NumberKilled column over those records. Where a record counts nobody killed or injured and the report lists a person with an injury, the people it lists. A count below zero adds nobody.
injured: People injured. Sum of the NumberInjured column over those records. Where a record counts nobody killed or injured and the report lists a person with an injury, the people it lists. A count below zero adds nobody.
pedestrian_crashes: Crashes where MotorVehicleInvolvedWith is B (Pedestrian), or whose report lists a pedestrian among the parties or the people injured.
bicycle_crashes: Crashes where MotorVehicleInvolvedWith is G (Bicycle), or whose report lists a bicyclist, a bicycle or an electric bicycle among the parties or the people injured.
killed_in_pedestrian_crashes, injured_in_pedestrian_crashes, killed_in_bicycle_crashes, injured_in_bicycle_crashes: everyone in the killed and injured columns who was in one of the junction's pedestrian or bicycle crashes, drivers and passengers included, not only the pedestrian or cyclist.
pedestrians_killed, pedestrians_injured, cyclists_killed, cyclists_injured: people in the CCRS InjuredWitnessPassengers file, joined on CollisionId, whose InjuredPersonType is Pedestrian or Bicyclist, in any crash at the junction. Killed is ExtentOfInjuryCode Fatal; injured is any other non-blank ExtentOfInjuryCode, including possible injury and complaint of pain. A person listed twice counts once where the report lists more people hurt than it counts. A death in a pedestrian crash can be a driver's, so these can differ from the four columns before them.
fatal_crashes: Crashes at a junction with someone in the killed column. It counts crashes, not people.
injury_or_fatal_crashes: Crashes with someone in the killed or the injured column. It counts crashes, not people.
crashes_2023, crashes_2024, crashes_2025: The crashes column split by year. They add up to it. 2025 is provisional.
latitude, longitude: The location the Census Bureau gives for the two streets.
second_source: What that location was checked against: ccrs (the crash records' own coordinates), google (Google's geocoder, checked for version 1), openstreetmap (OpenStreetMap's street map), city (the City of San Diego's street file), ccrs_riverside (crash records' point more than 50 meters away; published under the named exception).
suspected_serious_injuries: People the report lists with a serious injury (ExtentOfInjuryCode SuspectSerious, or SevereInactive, the State's older code), 2023 to 2025. They are among the people in the injured column.
fatal_or_serious_injury_crashes: Crashes with someone killed or listed with a serious injury, 2023 to 2025. It counts crashes, not people.
crashes_2016, crashes_2017, crashes_2018, crashes_2019, crashes_2020, crashes_2021, crashes_2022: Reported crashes in 2016 to 2022, which no other column includes. Blank: not known. The State's files have almost no local police reports for that year, or some of that year's reports may name the streets in a way the count could not place. A blank is not a zero.
roads_standard: The same two streets in one style, as the pages show them.
other_street_names: Where a street changes its name at the corner, the corner's other name.

OpenStreetMap was used only to check locations; no OpenStreetMap coordinate is in this file. (c) OpenStreetMap contributors, Open Database License (https://www.openstreetmap.org/copyright).
