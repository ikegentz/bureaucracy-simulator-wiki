---
layout: page
title: Water districts
permalink: /water-districts/
---

**Status: Simulated demand and delivery. District relationships and histories are inspectable.**

In B-Sim, a water district is a Stakeholder with an area it serves and
relationships to Features that supply water. Open the Inspector from the
Hat and stats strip and choose **Browse water districts**. You can also
inspect a source such as [Horsetooth Reservoir]({{ '/water-bodies/' | relative_url }})
and follow its Stakeholder relationships to see who draws from it.

<figure>
  <img src="{{ '/assets/topics/water-districts/front-range-territories.png' | relative_url }}" alt="Front Range map with water district footprints in lavender, teal, pink, and yellow around Fort Collins">
  <figcaption>The wider Front Range territory view. The colored footprints show the extent of modeled district service areas.</figcaption>
</figure>

Put on a [Stakeholder Hat]({{ '/survey/#stakeholder-hats' | relative_url }})
to emphasize that district’s supply route as you inspect shared facilities.

## Reading supply and demand

**Demand** is the water the district requests in the simulation. **Delivery**
is the amount that reaches it through modeled supply connections. A shortage
appears when delivery falls short of demand. **Water District History** plots
month-to-date demand and shortfall over completed days in the current session.

- Click a district Hat’s demand readout or choose **View district history** in
  the Inspector to start with that district.
- Turn on **Scene → Monthly water demand** or **Shortage to date** and select
  **Data** in the legend to start with up to five districts in view.
- Search the picker to add or remove series. Panning and changing Hats
  preserve the selection. **Use map view** explicitly replaces it.

A service area describes where a district operates. Its
[parcel collection]({{ '/parcels/#parcels-in-a-service-area' | relative_url }})
shows mapped land within the area. Individual customer connections require
their own evidence.

## An example from Front Range

The real East Larimer County Water District (ELCO) receives treated water
from the Soldier Canyon Filter Plant. The plant takes raw water from
Horsetooth Reservoir and the Cache la Poudre. The treatment authority serves
ELCO, North Weld County Water District, and Fort Collins–Loveland Water
District.
[ELCO's water sources](https://www.elcowater.org/source-of-elco-s-water) ·
[Soldier Canyon Water Treatment Authority](https://www.soldiercanyon.com/who-we-are)

B-Sim represents supply through the connections available in its model. See
[intakes and treatment facilities]({{ '/water-facilities/' | relative_url }})
for the separate Soldier Canyon sites and their supply chain. Read district
delivery and shortage as outcomes of that simulation, including its
modeled sources and constraints. The real system includes treatment,
distribution, and operating arrangements beyond what those totals describe.
