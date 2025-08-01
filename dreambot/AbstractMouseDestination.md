# org.dreambot.api.input.mouse.destination.AbstractMouseDestination

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/input/mouse/destination/AbstractMouseDestination.html)

Created with IntelliJ IDEA.

## Fields

- `static int AREA_DESTINATION` — 
- `static int ENTITY_DESTINATION` — 
- `static int MINIMAP_DESTINATION` — 
- `static int NULL` — 
- `static int POINT_DESTINATION` — 
- `static int POLYGON_DESTINATION` — 
- `static int RECTANGLE_DESTINATION` — 
- `static int SHAPE_DESTINATION` — 
- `static int TILE_DESTINATION` — 

## Methods

- ` boolean canInteract()` — Evaluates whether an interaction for this mouse destination is allowed to
 be performed.
- ` boolean canInteract ​(java.lang.String action)()` — 
- ` boolean contains ​(java.awt.Point point)()` — Determines if point is contained inside of destination shape.
- ` boolean contains ​( AbstractMouseDestination destination)()` — Determines if point is contained inside of destination shape.
- ` boolean containsMouse()` — Determines if the destination shape contains the mouse.
- ` java.awt.geom.Area getArea()` — Gets the area of the abstract destination shape.
- ` java.awt.Rectangle getBoundingBox()` — Gets the bounding box of the abstract destination shape.
- ` java.awt.Point getCenterPoint()` — Gets the center point within the bounding box of this mouse destination.
- ` java.awt.Rectangle getContainmentBounds()` — Gets the rectangle to contain the mouse inside.
- `abstract java.awt.Shape getDestinationShape()` — Gets the abstract destination shape.
- ` Condition getInterrupt()` — 
- ` java.awt.Point getSuitablePoint()` — Gets a gaussian distributed offset point within the bounding box of this mouse destination.
- ` T getTarget()` — Gets destination target.
- ` boolean handleCamera()` — Handles camera portion of event interaction.
- ` boolean handleCamera ​(boolean withZoom, Condition interrupt)()` — Handles camera portion of event interaction.
- ` boolean handleWalk()` — Handles walking portion of event interactions.
- `abstract boolean isVisible()` — Determines whether this destination is visible.
- ` void setContainmentBounds ​(java.awt.Rectangle containmentBounds)()` — Sets containment bounds rectangle.
- ` void setInterrupt ​( Condition interrupt)()` — 
- ` java.lang.String toString()` — 
- ` int type()` — Mouse destination type id.
- ` boolean valid()` — Determines if the current destination is valid and visible.
- ` boolean verifyPostInteract()` — Verification/callback after your interaction has been completed EntityDestination would implement this to check for crosshair color, for example.
