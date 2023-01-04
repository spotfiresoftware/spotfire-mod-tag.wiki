This Mod for TIBCO Spotfire® can be used to display a set of selectable tags that can be used to query a dataset based on keywords.

Each tag represents a unique comma separated value in a column. Selecting a tag will mark all rows where the corresponding value occurs. This marking can then be used to limit the data displayed in other visualizations.

<img src="https://community.tibco.com/servlet/rtaImage?eid=ka64z0000008RhP&feoid=00N4z000003259u&refid=0EM4z000003UmPM" alt="Tag Mod for TIBCO Spotfire®" width="520" height="325">

# Installation

## Opening the visualization in TIBCO Spotfire® Analyst

1. From this repository [Releases section](https://github.com/tibco/spotfire-mod-tag/releases), locate and download the .mod file.
2. Drag the .mod file into an analysis in TIBCO Spotfire® Analyst.

For information on how to use and share visualizations mods, [read the TIBCO Spotfire® documentation](https://docs.tibco.com/pub/sfire-analyst/latest/doc/html/en-US/TIB_sfire-analyst_UsersGuide/modvis/modvis_what_is_a_visualization_mod_.htm).

## Running the project in TIBCO Spotfire®

1. From this repository [Releases section](https://github.com/tibco/spotfire-mod-tag/releases), locate and download the source code.
2. [Build the project](https://github.com/tibco/spotfire-mod-list) in your preferred code editor. [Microsoft Visual Studio Code](https://code.visualstudio.com) is highly recommended.
3. Open an analysis in TIBCO Spotfire® and select Tools > Development > Create visualization mod from the menubar to connect to the project.

For information on how to get started with visualization mod development, [read the TIBCO Spotfire® documentation](https://docs.tibco.com/pub/sfire-analyst/latest/doc/html/en-US/TIB_sfire-analyst_UsersGuide/modvis/modvis_how_to_use_a_visualization_mod.htm).

# Data Requirement

**Every mod handles missing, corrupted and/or inconsistent data in different ways. It is advised to always review how the data is visualized.**

This visualization can be used to display tags in any data set with at least one categorical column.

# Setup

Let's say we have data about the people and their pets:

| Name   | Pet             |
| ------ | --------------- |
| Frank  | Dog             |
| Joe    | Dog, Cat        |
| Oliver | Cat,Dog         |
| Anna   | Dog, Cat        |
| Brie   | Dog, Cat, Mouse |
| Paula  | Cat, Mouse      |
| Eric   | Cat             |
| Jean   | Cat             |

A basic tag visualization can be configured to show one tag per Pet with the following settings:
* Tags = Pet

The resulting tag list will look like this:

<img src="https://community.tibco.com/servlet/rtaImage?eid=ka54z000000CucE&feoid=00N4z000003259m&refid=0EM4z000003W8ar" alt="Tag Mod for TIBCO Spotfire®" width="280" height="65">

# Configuration

The visualization can be configured by setting the tag axis.

# Usage

## Marking
* Clicking on a tag will mark all rows with the corresponding key value in all other visualizations that uses the same marking. You can mark several tags by Ctrl-clicking on them. Tags are marked when all rows corresponding to that tag is marked.
* Clicking outside the tags will unmark all rows. 