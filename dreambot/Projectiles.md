# org.dreambot.api.methods.interactive.Projectiles

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/methods/interactive/Projectiles.html)

When true, all() will only return projectiles with an end cycle >= the current game cycle.


## Methods

- `static @NonNull java.util.List<@NonNull Projectile > all()` — 
- `static @NonNull java.util.List<@NonNull Projectile > all ​(@NonNull java.lang.Integer... ids)()` — 
- `static @NonNull java.util.List<@NonNull Projectile > all ​(@NonNull Filter < Projectile > filter)()` — 
- `static @Nullable Projectile closest ​(@NonNull java.lang.Integer... ids)()` — 
- `static @Nullable Projectile closest ​(@NonNull Filter < Projectile > filter)()` — 
- `static @Nullable Projectile closest ​(@NonNull Filter < Projectile > filter,
       @NonNull Tile toTile)()` — 
- `static boolean isWithCycleCheck()` — When true, all() will only return projectiles with an end cycle >= the current game cycle.
- `static boolean npcIsTargeted ​( NPC npc)()` — Checks if there is a projectile targeting a given NPC
- `static boolean playerIsTargeted ​( Player player)()` — Checks if there is a projectile targeting a given Player
- `static void setWithCycleCheck ​(boolean withCycleCheck)()` — When true, all() will only return projectiles with an end cycle >= the current game cycle.
