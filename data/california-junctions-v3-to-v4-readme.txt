california-junctions-v3-to-v4.csv

The first line of the file has the column names. These notes say what it holds.

California junctions: every version 3.2.0 row and the version 4.0.0 row it became.
Version 4.0.0 merges rows in one city and county at the same published point whose road names differ only by a leading compass direction (N, S, E or W).
Method: https://theaccidentline.com/california-crash-data/methodology/#v4-0-0
v3_file, v4_file: california-junctions.csv (ranked) or california-junctions-under-10.csv (not ranked).
v3_rank, v4_rank: the row's place in california-junctions.csv, from 1. v3_county_rank, v4_county_rank: its place among that county's rows. Empty in the under-10 file, which is not ranked.
merged: "unchanged" (not merged; its rank can still move), "kept, others merged in" (this row's name and point are kept), or "merged into v4_roads" (this row is now part of that row).
Licence: CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/). Attribute "The Accident Line".
