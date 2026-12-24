california-crash-data.csv

The first line of the file has the column names. These notes say what it holds.

California crash counts by county, from the California Crash Reporting System (CCRS).
Source: California Highway Patrol, published on the California Open Data Portal,
  https://data.ca.gov/dataset/ccrs — public domain.
County codes: California Secretary of State, California County Codes.
Compiled by The Accident Line, https://theaccidentline.com/california-crash-data/
Dataset version 5.0.0, CCRS exports retrieved 2026-12-17. The most recent year is provisional.
Licence: CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/). Attribute "The Accident Line".
Cite the concept DOI: https://doi.org/10.5281/zenodo.22669152 - it always resolves to the newest version.
Version-specific: https://doi.org/10.5281/zenodo.25557560 pins v4.1.0, not this one. A DOI for 5.0.0 is minted by Zenodo on release.
Definitions and limitations: https://theaccidentline.com/california-crash-data/methodology/
acs_* columns: U.S. Census Bureau, American Community Survey 5-year estimates, 2020-2024, tables B08301 (Means of Transportation to Work) and B08201 (Household Size by Vehicles Available), Summary File retrieved 2026-12-13. Joined by county FIPS code.
Each acs_* value is one ACS 2020-2024 5-year estimate, the same on each year's row: not a count for that year. _moe is the published 90 percent margin of error. Blank means no published value. No rate is computed from them.
