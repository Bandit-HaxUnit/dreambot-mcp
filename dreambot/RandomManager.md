# org.dreambot.api.randoms.RandomManager

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/randoms/RandomManager.html)

Gets a random solver where the random solver's RandomSolver.getEventString() matches the given eventName.


## Methods

- ` void clearRegisteredSolvers()` — 
- ` void disableSolver ​(java.lang.String event)()` — 
- ` void disableSolver ​( RandomEvent event)()` — 
- ` void enableSolver ​(java.lang.String event)()` — 
- ` void enableSolver ​( RandomEvent event)()` — 
- ` BreakSolver getBreakSolver()` — 
- ` RandomSolver getCurrentSolver()` — 
- ` java.lang.Thread getRandomThread()` — 
- ` RandomSolver getSolver ​(java.lang.String eventName)()` — Gets a random solver where the random solver's RandomSolver.getEventString() matches the given eventName.
- ` WelcomeScreenSolver getWelcomeScreenSolver()` — 
- ` boolean isSolving()` — 
- ` boolean isUsingCustomBreakSolver()` — 
- ` void kill()` — 
- ` int onLoop()` — Does the login for checking and running a random solver
- ` void registerSolver ​( RandomSolver solver)()` — Registers a random solver with priority higher than default.
- ` void run()` — 
- ` void runRandomManager()` — 
- ` void setRandomThread ​(java.lang.Thread randomThread)()` — 
- ` void unregisterSolver ​(java.lang.String event)()` — Removes a random solvers with a given event string.
- ` void unregisterSolver ​( RandomEvent event)()` — Removes a random solver.
