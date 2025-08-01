# org.dreambot.api.script.listener.ExperienceListener

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/script/listener/ExperienceListener.html)

This is an experience listener used by scripts or other classes
 Events sent by a threaded experience listener, only dispatched while a script is running.
 Listener is stopped on script stop, and reset on new script start.


## Methods

- `default void onClientEvent ​( ExperienceEvent event)()` — 
- `default void onGained ​( ExperienceEvent event)()` — An event for when you gain experience
- `default void onLevelChange ​( ExperienceEvent event)()` — An event for when your boosted level changes (note, will fire on hitpoints change as well)
- `default void onLevelUp ​( ExperienceEvent event)()` — An event for when you gain a level (real level)
