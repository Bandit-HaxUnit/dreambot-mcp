# org.dreambot.api.input.mouse.destination.impl.MiniMapTileDestination

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/input/mouse/destination/impl/MiniMapTileDestination.html)

Creates an instance of a minimap destination from a given tile


## Methods

- ` java.awt.geom.Area getArea()` — Gets the area associated with the MiniMapTileDestination represented
 as an Ellipse2D with a diameter of Walking.getMinimapTargetSize() .
- ` java.awt.Rectangle getBoundingBox()` — Get the bounding box for the MiniMapTileDestination represented
 as a Rectangle with a width and height of Walking.getMinimapTargetSize() .
- ` java.awt.Shape getDestinationShape()` — Gets the abstract destination shape.
- ` java.awt.Point getSuitablePoint()` — Gets a gaussian distributed offset point within the bounding box of this mouse destination.
- ` boolean isVisible()` — Determines whether this destination is visible.
- ` int type()` — Mouse destination type id.
