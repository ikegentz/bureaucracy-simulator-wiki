---
layout: page
title: Water bodies
permalink: /water-bodies/
---

**Status: Storage is simulated for connected reservoirs. Other mapped water
bodies provide visual context.**

A water body is a mapped lake, reservoir, or pond. Where B-Sim models storage,
it can hold water between simulation steps, receive inflows, and pass water
downstream or supply a district through a modeled connection.

<figure>
  <img src="{{ '/assets/topics/water-bodies/horsetooth-inspector.png' | relative_url }}" alt="Horsetooth Reservoir outlined west of Fort Collins with its reservoir inspection panel open">
  <figcaption>Horsetooth Reservoir selected in Survey. The inspector shows the reservoir and its connected Features and Stakeholders.</figcaption>
</figure>

## What to inspect

Select open water in **Survey**. For a water body with modeled storage,
inspect the stored volume, capacity, percent full, operational reserve,
currently releasable volume, and storage headroom. **AF** means acre-feet, a
unit of volume. The reserve is the volume held back in the model. Headroom
tells you how much more the reservoir can hold.

Use **Features** to follow linked inlets, outlets, [stream reaches]({{ '/streams/' | relative_url }}), and contributing
[catchments]({{ '/catchments/' | relative_url }}). **Stakeholders** can show
the [water districts]({{ '/water-districts/' | relative_url }}) that draw
from the reservoir. Read the relationship label to see what each connection means.

## Horsetooth in the game and in Colorado

At Horsetooth, try following an inlet and then returning to the reservoir to
check its storage. The visible pool rises and recedes with simulated storage
over a fitted bed. That shoreline is an approximation: the game fits its bed
and water level to the storage model using available terrain evidence.

The real Horsetooth Reservoir stores water brought across the Continental
Divide by the Colorado–Big Thompson Project. It is part of a regional system
of diversions, conveyance, and storage. Local runoff is one way to understand
the shoreline on the map. The transmountain system explains why water arriving
there can come from far beyond the land immediately around it.
[U.S. Bureau of Reclamation](https://www.usbr.gov/gp/ecao/horsetooth_carter/index.html)

See the [Front Range shoreline release](https://ikegentz.github.io/bureaucracy-simulator-devlog/releases/2026-12-26-streams-and-shorelines/)
for screenshots of the Poudre and the Mill Creek inlet.
