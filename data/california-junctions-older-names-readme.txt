california-junctions-older-names.csv

The first line of the file has the column names. These notes say what it holds.

California junctions: the older names of each corner in dataset version 6.0.0.
The dataset counts one corner once, under every name its police reports give it. Use this file to find what became of a row you took from version 4.1.0 or 5.0.0.
Method: https://theaccidentline.com/california-crash-data/methodology/
older_name: a row of version 4.1.0 or 5.0.0, or a name in the reports that was never a row of its own (older_file, older_crashes and older_version are then empty).
older_file, file: california-junctions.csv (10 or more crashes, ranked) or california-junctions-under-10.csv (not ranked).
older_crashes: reported crashes, 2023 to 2025, as older_version published them.
roads: the row of version 6.0.0 this name is now counted in. roads_standard: the same name in one style of spelling.
joined_crashes: the crashes, 2023 to 2025, of the rows of older_version that are now in that row, added together. For a name that was never a row, those of the version that was current when the name was added. crashes: the row's crashes in version 6.0.0.
change: "now part of roads", "same name, other figures", "a name counted at roads" (and, where it fits two rows of one crossing, that it is counted at the busier), or why the row was taken out.
older_version: 4.1.0 or 5.0.0. New in version 6.0.0, and last, so no other column moved.
A row of version 5.0.0 that is not in this file has the same name and the same number of crashes in version 6.0.0 (116,143 rows). The same is true of a row of version 4.1.0 that is not in it.
Licence: CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/). Attribute "The Accident Line".
