# org.dreambot.api.randoms.LoginSolver

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/randoms/LoginSolver.html)

A constructor that allows you to override the event name
 This is used for extending our login solver


## Methods

- ` java.lang.String getDebugInfo()` — This will return state information about the solver useful for debugging
- ` void onFinish()` — Runs once at the end (when shouldExecute first returns false); This method can be optionally overridden
- ` int onLoop()` — Runs as long as shouldExecute returns true; This method must be overridden
- ` void onStart()` — Runs once when the random solver first activates; This method can be optionally overridden
- ` boolean shouldExecute()` — Checks whether the random even solver should execute; This method must be overridden
