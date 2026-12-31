---
layout: page
title: Plans and Build tools
permalink: /architect/
---

**Status: Playable draft planning for reservoirs, water routes, local
streets, and parcels.**

Use **Build → Plan → New plan** to start a draft or **Open plan** to load a
proposal such as Montava Phase G. The Plan panel shows child plans, features,
and constraints. A draft shows how the map would look with its edits applied.
Use **Save Draft** to keep experimenting later, **Discard Changes** to drop
unsaved edits, and **Commit** to apply a valid plan to the world.

## Streets and parcels

1. Set the **plan extent** around the land you want to change. With the extent
   tool, drag to add area or hold **Ctrl** and drag to subtract it.
2. Open **Build → Transportation → Street**. Choose straight or curved
   placement in the tool options. The preview shows the pavement before you
   place it. If any part leaves the extent, extend the plan before placing it.
3. To cut a section of a draft or mapped street, hold **Ctrl** and click where
   the cut should start. Follow the street to the second point. The red preview
   marks the proposed cut. The second click removes the section from the draft
   view. Mapped cuts are listed in the Plan panel.
4. A proposed street can mark an affected [parcel]({{ '/parcels/' | relative_url }})
   with a red X. A staged removal hides the whole mapped parcel and its buildings
   in the draft. The parcel has to fit inside the extent.

Mapped editing covers at-grade roads and tracks in the prepared Front Range
area. Bridge and tunnel structures remain scenery for this tool. Street
planning lays out pavement and connections. Traffic and construction
scheduling are outside the current simulation.

## Reservoirs and water routes

Use **Build → Hydrology → Waterbody** and **Stream** inside a plan.

1. Pick a site and shape the basin. The tools include **Draw shoreline**,
   **Add dam**, **Earthworks brush**, **Grade polygon**, and **Set pool** where
   the proposed geometry allows it. The terrain preview helps you read where
   water would sit and where the ground would change.
2. Use **Build → Hydrology → Stream** to choose an inlet and outlet and connect
   them to existing water Features. Set shoreline endpoints or edit route
   waypoints as needed. A gravity route has to descend. An engineered link
   gives you an alternative where the plan supports it.
3. Review constraints, capacity, and affected water users. Available views
   can show supply districts and a short comparison of modeled delivery.
   **Commit** applies a valid change. Closing the plan returns to the live view.
4. Return to [Survey]({{ '/survey/' | relative_url }}), advance time, and
   inspect [storage]({{ '/water-bodies/' | relative_url }}) and
   [deliveries]({{ '/water-districts/' | relative_url }}). Committed basin tools
   can operate inlet or outlet valves and adjust their rates where available.

## Beyond the Front Range slice

The current playable loop centers on surface water, storage, and public
supply. In development, municipal supply projects will give suppliers a larger
role in deciding who can use and operate new infrastructure. The planned
alluvial pilot explores wells, recharge, groundwater exchange, and delayed
effects on streams. Broader municipal government, land ownership and
permissions, agriculture, economic growth, and traffic simulation remain
design directions. Existing terrain, parcel, facility, and scenery data give
those systems a geographic starting point.
