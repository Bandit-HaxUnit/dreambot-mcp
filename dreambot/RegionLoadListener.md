# org.dreambot.api.script.listener.RegionLoadListener

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/script/listener/RegionLoadListener.html)

This is a region load listener used by scripts or other classes
 Events sent by a threaded region listener, only dispatched while a script is running.
 Listener is stopped on script stop, and reset on new script start.


## Methods

- `default void onRegionLoad ​(boolean dynamic)()` — Fires when a new region is loaded
