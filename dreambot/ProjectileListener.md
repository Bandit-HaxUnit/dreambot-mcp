# org.dreambot.api.script.listener.ProjectileListener

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/script/listener/ProjectileListener.html)

Deprecated. see preTargeted(Projectile)


## Methods

- `default void onTargeted ​( Projectile projectile, Tile target)()` — Deprecated. see preTargeted(Projectile)
- `default void postTargeted ​( Projectile projectile)()` — This method is called every frame after the target method is run, this is post-tile movements
 Note that the target information is already set in Projectile creation, targeted method updates projectile location and target locations
- `default void preTargeted ​( Projectile projectile)()` — This method is called every frame the target method is called, this is pre-tile movements
 Note that the target information is already set in Projectile creation, targeted method updates projectile location and target locations
