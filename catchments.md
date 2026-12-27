---
layout: page
title: Catchments
permalink: /catchments/
---

**Status: Modeled runoff and a selectable drainage area.**

A catchment is an area of land whose drainage converges at a common outlet.
That outlet can be a point along a stream or on the edge of a reservoir.
[U.S. Geological Survey](https://www.usgs.gov/water-science-school/science/watersheds-and-drainage-basins)

## Follow runoff in Survey

1. Open **Data** and turn on **Hydrology Topology** and the runoff overlay.
2. Select a catchment on land or click its rain icon when visible. The map
   highlights the footprint and animates a trace toward its receiving Feature.
3. Follow the receiver in **Features**. At Horsetooth, some nearby catchments
   drain directly into the [reservoir]({{ '/water-bodies/' | relative_url }}).
   Others join a mapped [stream]({{ '/streams/' | relative_url }}) first.

<figure>
  <img src="{{ '/assets/topics/catchments/horsetooth-runoff.png' | relative_url }}" alt="Highlighted catchment beside Horsetooth Reservoir with runoff arrows and the receiver named in the inspector">
  <figcaption>A selected catchment beside Horsetooth. The Features table names the reservoir it drains into.</figcaption>
</figure>

## What the trace represents

The trace follows the modeled route toward the receiver. The animation makes
direction and connectivity legible. Its travel time on screen is a visual cue.
Outside the game, the amount and timing of runoff depend on weather, soil,
vegetation, and surfaces such as roads or roofs. Some precipitation infiltrates
or evaporates before it reaches the outlet.
[U.S. Geological Survey](https://www.usgs.gov/water-science-school/science/watersheds-and-drainage-basins)
