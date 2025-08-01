# org.dreambot.api.input.mouse.algorithm.StandardMouseAlgorithm

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/input/mouse/algorithm/StandardMouseAlgorithm.html)

DreamBot's default implementation of mouse movement
 This should not be extended by scripters. If you want to create your own mouse algorithm, implement MouseAlgorithm Currently implements MouseMovementAlgorithm for backwards compatibility


## Methods

- ` double dynamicRandom()` — Dynamic random value based on the current characters user name.
- ` double getAccelerationDeviation()` — Calculates acceleration deviation using a dynamic random.
- ` double getAccelerationRate()` — Calculates acceleration rate using a dynamic random.
- ` double getAngleDeviationRate()` — Calculates angle deviation rate using a dynamic random.
- ` double getCanvasReportRate()` — Calculates canvas report rate.
- ` double getDecayDistanceExponent()` — Calculates the decay distance exponent using a dynamic random.
- ` double getDecelDecayRate()` — Calculates deceleration decay rate using a dynamic random.
- ` double getDecelRadiusDeviation()` — Calculates deceleration radius deviation using a dynamic random.
- ` double getMaxDecelDistance()` — Calculates max deceleration distance using a dynamic random.
- ` double getMaxdTheta()` — Calculates max theta value (d) using a dynamic random.
- ` double getMaxMagnitude()` — Calculates max magnitude using a dynamic random.
- ` double getMeanDecelRadius()` — Calculates mean deceleration radius using a dynamic random.
- ` double getMinDecelMagnitude()` — Calculates minimum deceleration magnitude using a dynamic random.
- ` double getMinMagnitude()` — Calculates minimum magnitude using a dynamic random.
- ` boolean handleClick ​( MouseButton button)()` — Handles the clicking process.
- ` boolean handleMovement ​( AbstractMouseDestination destination)()` — 
