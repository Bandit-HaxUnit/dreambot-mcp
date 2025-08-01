# org.dreambot.api.script.listener.SpawnListener

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/script/listener/SpawnListener.html)

This is a spawn listener used by scripts or other classes
 Events sent by an injected spawn listener, only dispatched while a script is running.
 Listener is stopped on script stop, and reset on new script start.
 New Injections required to use


## Methods

- `default void onGameObject ​( GameObject object)()` — Deprecated.
- `default void onGameObjectDespawn ​( GameObject object)()` — 
- `default void onGameObjectSpawn ​( GameObject object)()` — 
- `default void onGroundItemDespawn ​( GroundItem object)()` — 
- `default void onGroundItemSpawn ​( GroundItem object)()` — 
- `default void onGroundItemUpdate ​( GroundItem object)()` — 
- `default void onLocalPlayerSpawn ​( Player entity)()` — 
- `default void onNpcDespawn ​( NPC npc)()` — 
- `default void onNpcSpawn ​( NPC npc)()` — 
- `default void onPlayerDespawn ​( Player entity)()` — 
- `default void onPlayerSpawn ​( Player entity)()` — 
- `default void onProjectileSpawn ​( Projectile projectile)()` — This method is called after a projectile is created
 Note that the original target and origin information is set in Projectile creation, the raw x/y is not.
