# org.dreambot.api.script.loader.LocalLoader

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/script/loader/LocalLoader.html)

Created by Pandemic


## Methods

- `static void clear()` — 
- `static java.util.List<org.dreambot.internal.scripts.ScriptWrapper> getAllLocalScripts()` — 
- `static java.util.List< ScriptManifest > getAllScripts()` — 
- `static java.net.URLClassLoader getLoader ​(java.io.File myFile,
         java.util.List<java.lang.String> libNames)()` — 
- `static java.lang.Class<? extends AbstractScript > getScriptFromManifest ​( ScriptManifest manifest)()` — 
- `static java.util.List<java.lang.Class<? extends AbstractScript >> getScripts()` — 
- `static void loadScripts()` — Obtains a list of all defined sources and then
 iterates through all these sources attempting
 to find and load any scriptable entities.
- `static void reload()` — Clears all lists of entities and then reloads
- `static void resetLoader()` — 
