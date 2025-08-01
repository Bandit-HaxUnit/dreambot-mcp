# org.dreambot.api.input.mouse.destination.impl.TileDestination

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/input/mouse/destination/impl/TileDestination.html)

Created by Pandemic


## Methods

- ` boolean contains ​(java.awt.Point point)()` — Determines if point is contained inside of destination shape.
- ` java.awt.geom.Area getArea()` — Gets the area of the abstract destination shape.
- ` java.awt.Shape getDestinationShape()` — Gets the abstract destination shape.
- ` java.awt.Point getSuitablePoint()` — Gets a gaussian distributed offset point within the bounding box of this mouse destination.
- ` boolean handleCamera ​(boolean withZoom, Condition interrupt)()` — Handles camera portion of event interaction.
- ` boolean isVisible()` — Determines whether this destination is visible.
- ` int type()` — Mouse destination type id.
- ` boolean verifyPostInteract()` — Verification/callback after your interaction has been completed EntityDestination would implement this to check for crosshair color, for example.
