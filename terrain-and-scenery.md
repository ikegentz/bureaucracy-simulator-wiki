---
layout: page
title: Terrain and scenery
permalink: /terrain-and-scenery/
---

**Status: Terrain shapes physical plans. Mapped at-grade roads can be edited
in plans. Most scenery is visual context.**

The playable Front Range corridor covers Horsetooth, Fort Collins, the
Loveland area, and east toward Windsor. The wider map provides context around
the more detailed corridor. Cesium streams terrain and scenery in layers so
you can move from a regional view toward a street or shoreline. The installed
world includes its own assets for offline play.

Use **Scene → 3D scenery** to control building and other scene meshes.
**2D scenery** controls the flatter representation, including fine ground
details where available. The **Game** menu controls shadows. In
[Architect]({{ '/architect/' | relative_url }}), the shape of the terrain
affects how much water a basin can hold and whether a gravity route can descend
toward its destination.

## Land cover

**Scene → Natural** uses the ground materials and vegetation for a continuous
landscape. **NLCD** colors the land by class and shows a key. The classes
include developed land at several intensities, forest, shrubland, grassland,
pasture, crops, wetlands, water, barren ground, and snow and ice. These map
classes describe the ground cover used to seed the world. The time-varying
[weather model]({{ '/weather-and-time/' | relative_url }}) accounts for
simulated snow separately. [U.S. Geological Survey](https://pubs.usgs.gov/publication/fs20253001/full)

<figure>
  <img src="{{ '/assets/topics/terrain-and-scenery/land-cover.png' | relative_url }}" alt="NLCD view with color-coded land cover and a legend showing categories such as wetlands, developed land, grasslands, and crops">
  <figcaption>The NLCD ground view and its land-cover key.</figcaption>
</figure>

## Roads, rail, bridges, and paths

Roads, driveways, curb and lane markings, lots, sidewalks, trails, railway
alignments, and bridge structures help show what occupies a proposed site.
Many flat surfaces follow the ground, while structures such as bridge decks
can sit above it. Local terrain shaping helps keep routes and channels readable
where they meet. In a [plan]({{ '/architect/#streets-and-parcels' | relative_url }}),
you can cut a section of a mapped at-grade road or track and preview the gap.
Bridge and tunnel structures are visual. The current slice leaves vehicle
trips and rail operations to future simulation.

See the [Cesium cutover](https://ikegentz.github.io/bureaucracy-simulator-devlog/history/2026-11-20-switching-to-cesium/)
and [regional pavement release](https://ikegentz.github.io/bureaucracy-simulator-devlog/releases/2026-12-23-streets-at-ground-level/)
for earlier views of these layers.
