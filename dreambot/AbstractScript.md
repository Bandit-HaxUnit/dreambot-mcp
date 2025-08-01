# org.dreambot.api.script.AbstractScript

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/script/AbstractScript.html)

This is the base class of any script to be run on the client. Please note that this class requires a ScriptManifest to be present in order to show up in the client. What happens when a script is started: onStart(String...) is called if script parameters are passed, otherwise onStart() will be called The RandomManager is started, which will fire onSolverStart(RandomSolver) when those are wanting to run and onSolverEnd(RandomSolver) when they're complete onLoop() is then repeatedly called until the script is stopped After the script has stopped, onExit() is finally called


## Methods

- ` void buildRandomManager()` — Creates the random manager and thread for this script
- ` ScriptManager.State getCurrentState()` — 
- ` ScriptManifest getManifest()` — 
- ` RandomManager getRandomManager()` — 
- ` java.lang.Thread getRandomThread()` — 
- ` int getScriptId()` — 
- ` ScriptManager getScriptManager()` — 
- ` java.lang.String getSDNName()` — 
- ` java.lang.String getSDNParameters()` — This is arbitrary data you've included in the SDN as a String
- ` int getStoreId()` — 
- ` java.lang.String getThreadURL()` — 
- ` double getVersion()` — 
- ` boolean isPaused()` — 
- ` boolean isUserSponsor()` — Checks whether the DreamBot member logged into the client is a Sponsor or above
 (This includes but may not be limited to: Staff, Ex-Staff, Scripters, and Lead Designer)
- ` boolean isUserVIP()` — Checks whether the DreamBot member logged into the client is a VIP member or above
 (this includes but may not be limited to: Staff, Ex-Staff, Sponsor, Scripters,  and Lead Designer)
- ` void onExit()` — Called when the script ends.
- `abstract int onLoop()` — This is the script's primary loop that runs as long as the script does.
- ` void onPaint ​(java.awt.Graphics graphics)()` — Handles the graphic for the script.
- ` void onPaint ​(java.awt.Graphics2D graphics)()` — Handles the graphic for the script.
- ` void onPause()` — Called when the script is paused.
- ` void onResume()` — Called when the script is resumed.
- ` boolean onScheduledStop()` — Called when the DreamBot Scheduler wants to stop the current script.
- ` void onSolverEnd ​( RandomSolver solver)()` — Called after the random solver has ended.
- ` boolean onSolverStart ​( RandomSolver solver)()` — Called during the random solver reset stage, before solver.onStart is called.
- ` void onStart()` — Called when the script starts with no script parameters passed in.
- ` void onStart ​(java.lang.String... params)()` — Called when the script is started with parameters
- ` void run()` — 
- ` void setState ​( ScriptManager.State state)()` — 
- ` void stop()` — 
