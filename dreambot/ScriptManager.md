# org.dreambot.api.script.ScriptManager

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/script/ScriptManager.html)

Gets the currently selected account nickname from the Dreambot account manager

## Fields

- ` java.lang.String[] args` — 

## Methods

- ` boolean accountHasTotpKey()` — 
- ` void addListener ​(java.util.EventListener listener)()` — 
- ` void clearReloadedScript()` — 
- ` boolean containsListener ​(java.util.EventListener listener)()` — 
- ` org.dreambot.core.Account getAccount()` — 
- ` java.lang.String getAccountNickname()` — Gets the currently selected account nickname from the Dreambot account manager
- ` int getActiveInstances ​(int scriptId)()` — Get the active number of instances purchased (or trialed) to a user for a script currently in use
- ` java.util.List<java.lang.String> getAllScriptNames()` — Gets a list of all available script names
- ` java.lang.String[] getArgs()` — 
- ` AbstractScript getCurrentScript()` — 
- ` java.lang.Thread getIdleCameraThread()` — 
- ` java.lang.Thread getIdleMouseThread()` — 
- ` org.dreambot.internal.scripts.ScriptWrapper getLastRanScript()` — 
- ` java.lang.Object getLock()` — 
- `static ScriptManager getScriptManager()` — 
- ` ScriptManager.State getState()` — 
- ` int getTotalInstances ​(int scriptId)()` — Get the total number of instances purchased (or trialed) to a user for a script
- ` boolean hasPremiumScript ​(int productId)()` — Checks if the current user has access to a premium script
- ` boolean hasPurchasedScript ​(int productId)()` — Checks if the current user has an active purchase of a premium script
- ` boolean hasSDNScript ​(int scriptId)()` — Checks if the current user has access to an SDN script
- ` boolean isAccountSet()` — 
- ` boolean isPaused()` — 
- ` boolean isRunning()` — 
- ` void pause()` — 
- ` void reloadLastScript()` — 
- ` void removeListener ​(java.util.EventListener listener)()` — 
- ` void resetArgs()` — 
- ` void resume()` — 
- ` boolean setAccount ​(java.lang.String nickname)()` — 
- ` void start ​(java.lang.Class<? extends AbstractScript > scriptClass)()` — 
- ` void start ​(java.lang.String scriptName,
     java.lang.String... args)()` — 
- ` void start ​(org.dreambot.internal.scripts.ScriptWrapper scriptWrapper)()` — 
- ` AbstractScript startFromSchedule ​( AbstractScript script,
                 java.util.Map<java.lang.reflect.Field,​java.lang.Object> fields)()` — Deprecated.
- ` void stop()` — This will force stop the current script running, including killing the thread if necessary.
- ` void stopWithScheduledStop()` — This will attempt to stop the current script nicely by blocking up to 5 minutes until AbstractScript.onScheduledStop() returns true.
