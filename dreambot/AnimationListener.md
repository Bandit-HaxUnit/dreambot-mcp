# org.dreambot.api.script.listener.AnimationListener

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/script/listener/AnimationListener.html)

This is an animation listener used by scripts or other classes
 Events sent by a threaded animation listener, only dispatched while a script is running.
 Listener is stopped on script stop, and reset on new script start.
 New Injections required to use


## Methods

- `default void onNpcAnimation ​( NPC npc,
              int animation,
              int animationDelay)()` — Event method called with the Player whose animation is changed, the animation it changed to, and the animation delay value
- `default void onNPCSpotAnimation ​( NPC npc, SpotAnimation animation)()` — 
- `default void onPlayerAnimation ​( Player player,
                 int animation,
                 int animationDelay)()` — Event method called with the Player whose animation is changed, the animation it changed to, and the animation delay value
- `default void onPlayerSpotAnimation ​( Player player, SpotAnimation animation)()` — 
