---
layout: page
title: Water districts
permalink: /water-districts/
---

**Status: Simulated demand and delivery. Deeper supplier gameplay is in development.**

In B-Sim, a water district is a Stakeholder with an area it serves and
relationships to Features that supply water. Open **Data → Water supply** to
browse districts or open district history. You can also inspect a source such
as [Horsetooth Reservoir]({{ '/water-bodies/' | relative_url }}) and follow its
Stakeholder relationships to see who draws from it.

<figure>
  <img src="{{ '/assets/topics/water-districts/front-range-territories.png' | relative_url }}" alt="Front Range map with water district footprints in lavender, teal, pink, and yellow around Fort Collins">
  <figcaption>The wider Front Range territory view. The colored footprints show the extent of modeled district service areas.</figcaption>
</figure>

<figure>
  <img src="{{ '/assets/topics/water-districts/district-inspector.png' | relative_url }}" alt="A selected water district footprint and its relationship inspector beside the district history panel">
  <figcaption>Inspecting one district. The relationship panel identifies connected water Features, and the history panel sits alongside it.</figcaption>
</figure>

## Reading supply and demand

**Demand** is the water the district requests in the simulation. **Delivery**
is the amount that reaches it through modeled supply connections. A shortage
appears when delivery falls short of demand. District history lets you compare
these values over time. A service area describes where a district operates.
Individual customer connections require their own evidence.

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
for the separate Soldier Canyon sites and the development view of the supply
chain. Read
district delivery and shortage as outcomes of that simulation, including its
modeled sources and constraints. The real system includes treatment,
distribution, and operating arrangements beyond what those totals describe.
