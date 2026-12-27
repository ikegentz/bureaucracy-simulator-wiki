---
layout: page
title: Streams and conveyance
permalink: /streams/
---

**Status: Routing is simulated on connected reaches. Other mapped waterways
provide visual context.**

A **reach** is a segment of a waterway that B-Sim can inspect and connect to
other parts of the network. A river can span many reaches. Water can also move
between Features through engineered channels or closed connections.

| Type | What it means |
| --- | --- |
| Stream or river | A natural channel, such as the Cache la Poudre. A [catchment]({{ '/catchments/' | relative_url }}) can contribute runoff to a reach. |
| Canal or ditch | An engineered open channel that can divert or carry water between streams, reservoirs, and users. |
| Pipeline or tunnel | An enclosed route that can carry water across terrain or underground. Map lines may show a connection schematically when detailed geometry is unavailable. |

## Follow a route in Survey

Open **Scene → Hydrology Topology** and follow the arrowheads downstream.
Cyan marks mapped channels, amber marks routing through standing water, and
dashed violet marks buried or schematic links. A violet line shows a modeled
connection. Its exact alignment and construction type can require separate
source evidence.

Select a mapped reach to see its connected Features and current flow when
available. Flow in **cfs** measures cubic feet passing per second. A
[reservoir's]({{ '/water-bodies/' | relative_url }}) stored volume in
acre-feet measures how much water it holds.

<figure>
  <img src="{{ '/assets/topics/streams/horsetooth-topology.png' | relative_url }}" alt="Hydrology Topology around Horsetooth with cyan surface routes, amber routes across the reservoir, and dashed violet links">
  <figcaption>Hydrology Topology at Horsetooth. Arrowheads indicate direction and the line styles distinguish different kinds of connection.</figcaption>
</figure>

## Front Range examples

The Charles Hansen Feeder Canal carries Colorado–Big Thompson Project water
toward Horsetooth. The Pleasant Valley Pipeline carries raw Poudre River water
to the Soldier Canyon Filter Plant, which supplies [water districts]({{ '/water-districts/' | relative_url }}).
Those structures move water through the same region in different ways. B-Sim's
routing view shows modeled handoffs and direction at map scale. Use the
published project and utility sources for the real facilities and their routes.
[U.S. Bureau of Reclamation](https://www.usbr.gov/gp/aop/cbt/10cbt.pdf#page=60) ·
[ELCO's water sources](https://www.elcowater.org/source-of-elco-s-water)
