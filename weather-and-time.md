---
layout: page
title: Weather and time
permalink: /weather-and-time/
---

**Status: Simulated for the surface-water slice.**

The date at the bottom of [Survey]({{ '/survey/' | relative_url }}) is the
simulation calendar. **Advance day** settles the next day so you can check
what changed in [reservoir storage]({{ '/water-bodies/' | relative_url }})
and [district deliveries]({{ '/water-districts/' | relative_url }}).
**Advance month** requests a longer advance. Day-by-day steps make it easier
to compare what happens before and after a project. An open Architect draft
pauses advancement at a completed tick while you work.

## Precipitation, snow, and runoff

**Data → Hydrology → Previous-day precipitation** shows the most recently
completed day where data is available. Select a [catchment]({{ '/catchments/' | relative_url }})
to see the date and precipitation depth. Use **Hydrology Topology** and
**Show catchment runoff** to find the receiving reach or storage Feature.
The runoff trace shows its route. Use the precipitation readout for the
amount that fell.

The model uses simplified precipitation, snowpack, melt, and runoff
accounting. Snow stores water for later melt, so precipitation and surface
runoff can occur at different times. In real watersheds, snow water
equivalent measures the depth of water a snowpack would yield when melted.
Soil storage, groundwater exchanges, and return flows add processes beyond
the current surface-water slice.
[USDA Natural Resources Conservation Service](https://www.nrcs.usda.gov/resources/education-and-teaching-materials/climate-glossary)
