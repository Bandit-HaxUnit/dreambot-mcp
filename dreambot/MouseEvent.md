# org.dreambot.api.input.event.impl.mouse.MouseEvent

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/input/event/impl/mouse/MouseEvent.html)

Mouse event that handles the full movement and click process based on the fields you pass in.
 You can use whatever implementation of AbstractMouseDestination that you need. These examples use PointDestination Examples:
 To just move the mouse with no clicks, you would use MouseEvent<PointDestination> event = new MouseEvent<>(new PointDestination(100, 300), MouseMode.NONE, MouseButton.NULL);
 event.run(); In order to drag with the left mouse button you'd use: MouseEvent<PointDestination> event = new MouseEvent<>(new PointDestination(100, 300), MouseMode.DRAG, MouseButton.LEFT_CLICK);
 event.run(); The middle mouse button is the same but with MouseButton.MIDDLE_CLICK

 In order to click at your current position you can either use new PointDestination(Mouse.getPosition()) or you can pass in a null destination.
 This example will call MouseAlgorithm.handleClick(MouseButton) with the supplied mouse button (left click in this case) MouseEvent<PointDestination> event = new MouseEvent<>(null, MouseMode.FULL_CLICK, MouseButton.LEFT_CLICK);
 event.run();


## Methods

- ` Condition completed()` — Abstract Condition used to determine if
 current event is complete.
- ` boolean equals ​(java.lang.Object o)()` — 
- ` Condition failed()` — Abstract Condition used to determine if
 current event has failed.
- ` T getDestination()` — 
- ` MouseButton getMouseButton()` — 
- ` MouseMode getMouseMode()` — 
- ` long getTimeout()` — 
- ` Condition getWheelCondition()` — 
- ` WheelMode getWheelMode()` — 
- ` int hashCode()` — 
- ` boolean isCompleted()` — 
- ` boolean isFailed()` — 
- ` void run()` — Runs the event.
- ` void setCompleted ​(boolean completed)()` — 
- ` void setDestination ​( T destination)()` — 
- ` void setFailed ​(boolean failed)()` — 
- ` void setMouseButton ​( MouseButton mouseButton)()` — 
- ` void setMouseMode ​( MouseMode mouseMode)()` — 
- ` void setTimeout ​(long timeout)()` — 
- ` void setWheelCondition ​( Condition wheelCondition)()` — 
- ` void setWheelMode ​( WheelMode wheelMode)()` — 
- ` java.lang.String toString()` — 
