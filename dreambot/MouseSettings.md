# org.dreambot.api.methods.input.mouse.MouseSettings

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/methods/input/mouse/MouseSettings.html)

Do not worry about this class too much. This class specifies the settings for the mouse controller.


## Methods

- ` int getAccelerationDeviation()` — 
- ` int getAccelerationRate()` — 
- ` java.lang.String getAction()` — Gets the action of the target
- ` int getAngleDeviationRate()` — 
- ` java.awt.Rectangle getBounds()` — Gets the Rectangle of the bounds
- ` int getCalcsPerSecond()` — 
- ` double getDecayDistanceExponent()` — 
- ` double getDecelDecayRate()` — 
- ` int getDecelRadiusDeviation()` — 
- ` int getMaxDecelDistance()` — 
- ` int getMaxdTheta()` — 
- ` int getMaxMagnitude()` — 
- ` int getMeanDecelRadius()` — 
- ` int getMinDecelMagnitude()` — 
- ` int getMinMagnitude()` — 
- `static MouseTiming getMouseTiming()` — Returns the client's mouse timing generator, used to determine the time in milliseconds between pressing down and releasing the mouse buttons
- ` java.lang.String getObject()` — Gets the object of the target
- ` MouseSettings.Hand getPreferredHand()` — Gets preferred hand
- ` java.awt.Rectangle getRectDest()` — 
- `static int getSpeed()` — Returns the client's current speed, between 1 and 100.
- ` boolean isClick()` — Gets whether should click
- ` boolean isDrag()` — Gets whether it should drag
- ` boolean isLeftClick()` — Returns whether it's left click
- ` boolean isMultiThread()` — Whether or not it is multithreaded
- ` boolean isOvershoot()` — Gets whether it should overshoot
- ` boolean isRightClick()` — Gets whether it's right click
- ` boolean isUseMiddleMouseInInteracts()` — 
- ` boolean isWalking()` — 
- ` double r()` — 
- ` void reset()` — Resets mouse settings
- `static void resetMouseTimings()` — Resets mouse timings to their client default
- ` MouseSettings resetSpeed()` — 
- ` MouseSettings setAction ​(java.lang.String action)()` — Sets the action
- ` MouseSettings setBounds ​(java.awt.Rectangle bounds)()` — Sets bounds the mouse cannot leave during events
- ` MouseSettings setClick ​(boolean click)()` — Sets click
- ` MouseSettings setDrag ​(boolean drag)()` — Sets drag
- ` MouseSettings setLeftClick ​(boolean leftClick)()` — Sets whether it's left click
- `static void setMouseTiming ​( MouseTiming mouseTiming)()` — 
- ` void setMultiThread ​(boolean multiThread)()` — Sets multithreaded true or false
- ` MouseSettings setObject ​(java.lang.String object)()` — Sets the object
- ` MouseSettings setOvershoot ​(boolean overshoot)()` — Sets overshoot
- ` void setPreferredHand ​( MouseSettings.Hand preferredHand)()` — Sets preferred hand (Left/Right)
- ` MouseSettings setRectDest ​(java.awt.Rectangle rectDest)()` — 
- ` MouseSettings setRightClick ​(boolean rightClick)()` — Sets right click
- `static void setSpeed ​(int accel)()` — 
- ` MouseSettings setTarget ​(java.lang.String action,
         java.lang.String object)()` — Sets the target
- ` void setUseMiddleMouseInInteracts ​(boolean useMiddleMouseInInteracts)()` — 
- ` MouseSettings setWalking ​(boolean walk)()` — 
