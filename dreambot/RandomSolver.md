# org.dreambot.api.randoms.RandomSolver

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/randoms/RandomSolver.html)

This will return state information about the solver useful for debugging


## Methods

- ` void disable()` — 
- ` void enable()` — 
- ` java.lang.String getDebugInfo()` — This will return state information about the solver useful for debugging
- ` java.lang.String getEventString()` — 
- ` int getMinimumRest()` — 
- ` boolean isEnabled()` — 
- ` boolean isForceDisable()` — 
- ` long lastRan()` — 
- ` void onFinish()` — Runs once at the end (when shouldExecute first returns false); This method can be optionally overridden
- `abstract int onLoop()` — Runs as long as shouldExecute returns true; This method must be overridden
- ` void onPaint ​(java.awt.Graphics graphics)()` — Handles the graphic for the script.
- ` void onPaint ​(java.awt.Graphics2D graphics)()` — Handles the graphic for the script.
- ` void onStart()` — Runs once when the random solver first activates; This method can be optionally overridden
- ` void setForceDisable ​(boolean forceDisable)()` — 
- `abstract boolean shouldExecute()` — Checks whether the random even solver should execute; This method must be overridden
