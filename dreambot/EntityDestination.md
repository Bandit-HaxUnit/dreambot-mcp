# org.dreambot.api.input.mouse.destination.impl.EntityDestination

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/input/mouse/destination/impl/EntityDestination.html)

Created with IntelliJ IDEA.


## Methods

- ` boolean contains ​(java.awt.Point point)()` — Determines if point is contained inside of destination shape.
- ` boolean containsMouse()` — Determines if the destination shape contains the mouse.
- ` java.awt.Shape getDestinationShape()` — Gets the abstract destination shape.
- ` java.awt.Point getSuitablePoint()` — Gets a gaussian distributed offset point within the bounding box of this mouse destination.
- ` boolean handleCamera()` — Handles camera portion of event interaction.
- ` boolean handleCamera ​(boolean withZoom, Condition interrupt)()` — Handles camera portion of event interaction.
- ` boolean handleWalk()` — Handles walking portion of event interactions.
- ` boolean isVisible()` — Determines whether this destination is visible.
- ` int type()` — Mouse destination type id.
- ` boolean verifyPostInteract()` — Verification/callback after your interaction has been completed EntityDestination would implement this to check for crosshair color, for example.
